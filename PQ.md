# Post-Quantum (PQ) Migration Notes

Status and procedure for post-quantum cryptography in this dotfiles repository (OpenSSH and GnuPG).

Reviewed with OpenSSH 10.6p2 and GnuPG 2.5.24 (libgcrypt 1.12.4).

## Table of contents

- [Threat model](#threat-model)
- [OpenSSH](#openssh)
  - [Current state](#current-state)
  - [Verifying a host](#verifying-a-host)
  - [Adding a host without PQ support](#adding-a-host-without-pq-support)
  - [PQ signatures (future)](#pq-signatures-future)
- [GnuPG](#gnupg)
  - [Current state](#current-state-1)
  - [Migration plan: add a PQ encryption subkey](#migration-plan-add-a-pq-encryption-subkey)
    - [1. Prepare](#1-prepare)
    - [2. Import the backup into the temporary home](#2-import-the-backup-into-the-temporary-home)
    - [3. Add the PQ subkey](#3-add-the-pq-subkey)
    - [4. Export from the temporary home](#4-export-from-the-temporary-home)
    - [5. Import into the real ~/.gnupg](#5-import-into-the-real-gnupg)
    - [6. Clean up](#6-clean-up)
    - [7. Publish and test](#7-publish-and-test)
  - [Backing up GnuPG](#backing-up-gnupg)
  - [Restore the secret subkeys only](#restore-the-secret-subkeys-only)
  - [Open decisions](#open-decisions)
- [Review checklist (periodic)](#review-checklist-periodic)

## Threat model

- **Key exchange / encryption:** vulnerable to "harvest now, decrypt later". Traffic recorded today could be decrypted by a future quantum computer. This is the urgent part, so hybrid PQ algorithms are used.
- **Signatures / authentication:** cannot be forged retroactively. Migration is less urgent and tooling support is still immature.

## OpenSSH

### Current state

Configured in `private_dot_ssh/config` (global) and `private_dot_ssh/config.d/*` (per host).

| Setting | Value |
|---|---|
| `KexAlgorithms` | `mlkem768x25519-sha256`, `sntrup761x25519-sha512` (PQ hybrid only, no classical fallback) |
| `Ciphers` | `chacha20-poly1305@openssh.com`, `aes256-gcm@openssh.com` |
| `MACs` | `hmac-sha2-512-etm@openssh.com`, `hmac-sha2-256-etm@openssh.com` |
| `HostKeyAlgorithms` | Ed25519 (and certs), then `rsa-sha2-512`/`rsa-sha2-256` (and certs). No SHA-1 `ssh-rsa`. |
| User keys | Ed25519 (`id_ed25519_sk` for GitHub, FIDO2-backed) |

Per-host exceptions:

- `pve01` (`config.d/homelab`) additionally allows `curve25519-sha256` as fallback, because PQ support of that server is unverified. Remove the fallback once it is confirmed to support ML-KEM.
- `github.com` (`config.d/github`) is PQ-only. Verified on 2026-12-06 that GitHub accepts both `mlkem768x25519-sha256` and `sntrup761x25519-sha512`.

### Verifying a host

Force a single PQ algorithm and ignore the local config:

```sh
ssh -F /dev/null -o BatchMode=yes -o KexAlgorithms=mlkem768x25519-sha256 -v user@host 2>&1 | grep 'kex: algorithm'
ssh -F /dev/null -o BatchMode=yes -o KexAlgorithms=sntrup761x25519-sha512 -v user@host 2>&1 | grep 'kex: algorithm'
```

If the line `kex: algorithm: ...` appears, the server supports the algorithm (authentication may still fail afterwards, which is irrelevant for this test).

Check the effective config for a host:

```sh
ssh -G <host> | grep -E '^(kexalgorithms|ciphers|macs|hostkeyalgorithms) '
```

### Adding a host without PQ support

Hosts that only offer classical KEX need an explicit entry, because the global setting rejects them:

```sshconfig
Host legacy-host
  KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha512,curve25519-sha256
```

Keep PQ algorithms first so PQ is negotiated whenever available.

### PQ signatures (future)

OpenSSH 10.6 already knows `ssh-mldsa44-ed25519` (ML-DSA-44 + Ed25519 hybrid), e.g. default identity `~/.ssh/id_mldsa44_ed25519`. Servers rarely offer it, so it is **not** enabled in `HostKeyAlgorithms` or used for authentication yet. Revisit when GitHub or other servers advertise it (see `server-sig-algs` in `ssh -v` output).

## GnuPG

### Current state

Configured in `private_dot_gnupg/gpg.conf`.

- Preferences: `SHA512 SHA384 SHA256 AES256 ZLIB Uncompressed`
- Legacy algorithms rejected: `weak-digest SHA1`, `disable-cipher-algo 3DES|IDEA|CAST5`. Old files encrypted with these can no longer be decrypted; remove the lines if needed.
- Strong S2K settings (SHA512, AES256, max count).

Key `5B27 0D6B 6BBD 7FC9 86EB 6BD5 9BEE 9280 430E 33B0` (primary key is offline, `sec#`):

| Subkey | Algorithm | Usage | Expires |
|---|---|---|---|
| `CC475A552C299D3B` | Ed25519 | Sign | 2028-06-24 |
| `4796CEF4BD35A2B7` | Curve25519 (cv25519) | Encrypt | 2028-06-24 |
| `964C06AD8D138ACB` | Ed25519 | Authenticate (SSH via gpg-agent) | 2028-06-24 |

The key is modern but **not post-quantum**: the encryption subkey (cv25519) is the part exposed to harvest-now-decrypt-later.

### Migration plan: add a PQ encryption subkey

GnuPG 2.5 supports Kyber (ML-KEM-768 + X25519 composite) as `ky768_cv25519`. Ed25519 signatures have no PQ replacement in GnuPG; keep them.

> [!WARNING]
> GnuPG 2.5.x is the development branch. Not all software can use PQ keys: older GnuPG, Thunderbird, ProtonMail, Sequoia and others may not support them. Keep the cv25519 subkey alongside the PQ subkey so classical senders keep working.

Backup location: `~/.gnupg_20230626` (key `9BEE9280430E33B0`):

| File | Content |
|---|---|
| `9BEE9280430E33B0.priv.asc` | Secret key: primary key **and** all subkeys |
| `9BEE9280430E33B0.sub_priv.asc` | Secret subkeys only (no primary key) |
| `9BEE9280430E33B0.pub.asc` | Public key |
| `9BEE9280430E33B0.rev` | Revocation certificate (do **not** import unless you want to revoke the key) |
| `trustdb.txt` | Exported ownertrust values |

Run all steps in **one shell session** so `GNUPGHOME` stays set. The primary key only ever lives in the temporary home, never in `~/.gnupg`.

Replace `<FPR>` with `5B270D6B6BBD7FC986EB6BD59BEE9280430E33B0`.

#### 1. Prepare

```sh
# Prerequisite: GnuPG >= 2.5 (gpg --version must list Kyber under Pubkey)
cp -a ~/.gnupg ~/.gnupg.bak-$(date +%Y%m%d)

export TMPGPG=$(mktemp -d)         # remember the path for the clean-up in step 6
export GNUPGHOME="$TMPGPG"
chmod 700 "$GNUPGHOME"
mkdir "$TMPGPG/export"

# pinentry for the temporary home (macOS)
echo 'pinentry-program /opt/homebrew/bin/pinentry-mac' > "$GNUPGHOME/gpg-agent.conf"
gpgconf --kill gpg-agent
```

#### 2. Import the backup into the temporary home

```sh
gpg --import ~/.gnupg_20230626/9BEE9280430E33B0.pub.asc
gpg --import ~/.gnupg_20230626/9BEE9280430E33B0.priv.asc     # asks for the passphrase
gpg --import-ownertrust ~/.gnupg_20230626/trustdb.txt

gpg --list-secret-keys --keyid-format long --with-subkey-fingerprints
```

Expected: `sec ed25519/9BEE9280430E33B0 [C]` (no `#`) with subkeys `[S]` `CC475A552C299D3B`, `[E]` `4796CEF4BD35A2B7`, `[A]` `964C06AD8D138ACB`.

> [!NOTE]
> The backup dates from the original key creation. If the expiry was extended later (current value: 2028-06-24), the backup may contain an older date. Compare with `gpg --list-keys` on the daily machine. If they differ, import the current public key on top (`gpg --import <current pub.asc>`) before continuing.

#### 3. Add the PQ subkey

```sh
gpg --quick-add-key <FPR> ky768_cv25519 encr 2y
gpg --list-keys --keyid-format long --with-subkey-fingerprints     # verify the new [E] subkey

# Optional: update preferences (gpg.conf only affects newly created keys)
gpg --edit-key <FPR>
#   gpg> setpref SHA512 SHA384 SHA256 AES256 ZLIB Uncompressed
#   gpg> save
```

#### 4. Export from the temporary home

Export the files needed for the daily machine:

```sh
gpg --armor --export <FPR> > "$TMPGPG/export/pub.asc"
gpg --armor --export-secret-subkeys <FPR> > "$TMPGPG/export/subkeys.asc"   # secret material!
```

Then create a new full offline backup, because the key changed. Follow [Backing up GnuPG](#backing-up-gnupg), case A (the temporary home still contains the primary key).

#### 5. Import into the real `~/.gnupg`

The new subkey exists only in the temporary home, so it is transferred via the export files. The files are in `$TMPGPG/export`, so do **not** delete the temporary home yet.

```sh
gpgconf --kill gpg-agent            # stop the temporary agent
unset GNUPGHOME                     # back to ~/.gnupg

gpg --import "$TMPGPG/export/pub.asc"
gpg --import "$TMPGPG/export/subkeys.asc"
gpg --list-secret-keys --keyid-format long
```

Expected: `sec#` (primary key still offline) and four subkeys: `[S]`, `[E]` cv25519, `[A]` and the new `[E]` `ky768_cv25519`. Ownertrust is already set there. The subkeys remain protected by the same passphrase.

#### 6. Clean up

```sh
gpgconf --kill gpg-agent
rm -P "$TMPGPG"/export/*            # -P overwrites; no guarantee on SSDs
rm -rf "$TMPGPG"                    # temporary home incl. the primary key
unset TMPGPG
```

Keep the new offline backup on offline storage (encrypted volume), not on the daily machine.

#### 7. Publish and test

- Publish the updated public key where others use it to **encrypt** to you (`keys.openpgp.org`, Proton, etc.).
- GitHub only needs the public key to verify **signatures**. The PQ subkey is an encryption subkey and is not used there, so no upload is needed. Re-upload only if the signing subkey or the expiry date changed. If you upload a key containing the Kyber subkey, GitHub may fail to parse it (untested): test first and keep the old entry until it works.
- Test: `echo test | gpg --encrypt --recipient <FPR> | gpg --decrypt` (GnuPG prefers the newest suitable encryption subkey).
- Recipients without PQ support keep using the cv25519 subkey; verify with a non-GnuPG-2.5 client that the unknown subkey does not cause problems before publishing widely.

Rollback: revoke the PQ subkey (`gpg --edit-key <FPR>`, select it with `key N`, `revkey`; needs the primary key) and re-publish.

### Backing up GnuPG

| File | Command | Content |
|---|---|---|
| `$KEYID.pub.asc` | `--export` | Public key (incl. subkeys, user IDs, signatures) |
| `$KEYID.priv.asc` | `--export-secret-keys` | Secret **primary key and all secret subkeys** |
| `$KEYID.sub_priv.asc` | `--export-secret-subkeys` | Secret **subkeys only** (primary key replaced by a stub), for restoring the daily machine |
| `trustdb.txt` | `--export-ownertrust` | Ownertrust values |
| `$KEYID.rev` | `--gen-revoke` | Revocation certificate (keep it very safe, anyone with access can revoke the key) |

A complete backup consists of exported files, not of a copy of `~/.gnupg` alone. The exported files are portable between GnuPG versions and machines. The examples use the environment variable `KEYID` instead of the literal key ID (the last 16 hex digits of the fingerprint). Determine it from the public key, so it works in case A and B (with only a stub of the secret key). Pass your user ID or e-mail address, because the keyring usually contains other public keys as well; the first `pub` record is the primary key:

```sh
KEYID=$(gpg --list-keys --with-colons <e-mail> | awk -F: '/^pub:/ {print $5; exit}')
echo "$KEYID"   # expected: 9BEE9280430E33B0
```

Case A: the home contains the primary key (`gpg -K` shows `sec`, for example the temporary home during migration). This yields the full backup, including the subkey-only file used by the restore:

```sh
BACKUP=~/.gnupg_$(date +%Y%m%d)
mkdir -m 700 "$BACKUP"

gpg --armor --export "$KEYID" > "$BACKUP/$KEYID.pub.asc"
gpg --armor --export-secret-keys "$KEYID" > "$BACKUP/$KEYID.priv.asc"   # asks for the passphrase
gpg --armor --export-secret-subkeys "$KEYID" > "$BACKUP/$KEYID.sub_priv.asc"
gpg --export-ownertrust > "$BACKUP/trustdb.txt"

# Only if no revocation certificate exists yet (the old one stays valid for the primary key)
gpg --output "$BACKUP/$KEYID.rev" --gen-revoke "$KEYID"
```

Case B: the daily machine (`gpg -K` shows `sec#`, the primary key is offline). Only the subkeys can be exported there. This does **not** replace the full backup from case A, but is enough to back up a changed daily setup:
ß
```sh
gpg --armor --export "$KEYID" > "$BACKUP/$KEYID.pub.asc"
gpg --armor --export-secret-subkeys "$KEYID" > "$BACKUP/$KEYID.sub_priv.asc"
gpg --export-ownertrust > "$BACKUP/trustdb.txt"
```

Verify the backup before relying on it. `secret key` is the primary key, `secret sub key` are the subkeys (in `sub_priv.asc` the primary key is only a stub, so `secret key` carries no usable key material there):

```sh
gpg --list-packets "$BACKUP/$KEYID.priv.asc" | grep -E '^:(secret key|secret sub key|public key)'
```

When the backup is complete, remove the helper variables from the shell:

```sh
unset KEYID BACKUP
```

Optionally also keep a copy of the configuration (`gpg.conf`, `gpg-agent.conf`, `dirmngr.conf`, `scdaemon.conf`). This is not needed here, because the configuration is managed by chezmoi in this repository.

Storage:

- Keep the backup on offline storage (encrypted volume or removable medium), not on the daily machine.
- A new full backup is needed whenever the key changes (new subkey, extended expiry, new user ID); update the revocation certificate only if it is lost.
- Test the restore (see below) once with a temporary home.

### Restore the secret subkeys only

Use this to set up a (new or reinstalled) daily machine without the primary key ever being stored there. `<BACKUP>` is the backup directory, for example `~/.gnupg_20261207`. The backup contains `sub_priv.asc` (see [Backing up GnuPG](#backing-up-gnupg)), so the restore is a plain import:

```sh
# 1. Import public key, secret subkeys and ownertrust into ~/.gnupg
gpg --import <BACKUP>/<KEYID>.pub.asc
gpg --import <BACKUP>/<KEYID>.sub_priv.asc     # asks for the passphrase
gpg --import-ownertrust <BACKUP>/trustdb.txt

# 2. Verify
gpg -K --keyid-format long
```

Expected result: `sec#` (primary key not present) and all secret subkeys (`[S]`, `[E]` cv25519, `[A]` and, if already added, the `ky768_cv25519` `[E]` subkey). If it shows `sec` without `#`, the primary key was imported by mistake. Remove the secret keys with `gpg --delete-secret-keys <FPR>` and import `sub_priv.asc` again.

If a backup has no `sub_priv.asc` (created without it), extract the subkeys first: import `pub.asc` and `priv.asc` into a temporary `GNUPGHOME` (see steps 1-2 of the [Migration plan](#migration-plan-add-a-pq-encryption-subkey)), run `gpg --armor --export-secret-subkeys <FPR> > sub_priv.asc` there, and import that file as above.

To restore the **full** key (for example for the PQ migration), follow steps 1-2 of the [Migration plan](#migration-plan-add-a-pq-encryption-subkey) instead.

### Open decisions

- Whether to keep the cv25519 subkey long term (needed for compatibility) or drop it after all relevant clients support PQ.
- Whether the YubiKey (`scdaemon.conf`) matters here: the Kyber subkey is a software key, because the current YubiKey 5 does not support ML-KEM.

## Review checklist (periodic)

- [ ] `ssh -V` / `gpg --version` current; new PQ algorithms available?
- [ ] `pve01` and other hosts: PQ KEX supported now? Remove the `curve25519-sha256` fallbacks.
- [ ] Servers advertising `ssh-mldsa44-ed25519`? Consider PQ host key and user key.
- [ ] GnuPG PQ support in the stable branch and in the clients used by correspondents.
- [ ] Key expiry (2028-06-24): extend or rotate, ideally to include PQ.
