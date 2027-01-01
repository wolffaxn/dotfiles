# Post-Quantum (PQ) Migration Notes

Status and procedure for post-quantum cryptography in this dotfiles repository (OpenSSH and GnuPG).

Reviewed with OpenSSH 10.7p2 and GnuPG 2.5.24 (libgcrypt 1.12.5).

## Table of contents

- [Threat model](#threat-model)
- [OpenSSH](#openssh)
  - [Current state](#current-state)
  - [Verifying a host](#verifying-a-host)
  - [Adding a host without PQ support](#adding-a-host-without-pq-support)
  - [PQ signatures and Ed25519 migration](#pq-signatures-and-ed25519-migration)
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

- **Key exchange / encryption:** vulnerable to "harvest now, decrypt later". Traffic recorded today could be decrypted by a future quantum computer or cryptanalytic breakthrough. This has the highest urgency, so hybrid PQ algorithms are used.
- **Signatures / authentication and sub-384-bit ECC:** Following the [USG Follow-Up Joint Statement on Post-Quantum Cryptography](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) (2026-12-30) and updated NIST transition timelines, prime-field elliptic curves smaller than 384 bits (explicitly P-256, Ed25519, and standalone X25519/Curve25519), DSA, deprecated DH groups, and pairing-based ECC are targeted for accelerated migration (NIST: deprecated immediately, disallowed after 2027-12-31).
- **Interim classical alternatives:** Where PQ signatures (ML-DSA) are not yet supported, NIST P-384, P-521, and RSA (≥ 3072-bit) remain permitted as transitional choices (NIST: deprecated after 2028-12-31, disallowed after 2032-12-31).
- **Hybrid PQ constructions:** Combining ML-KEM with X25519 (e.g. `mlkem768x25519-sha256`, `ky768_cv25519`) remains protected by the ML-KEM component even if X25519 is weakened.

## OpenSSH

### Current state

Configured in `private_dot_ssh/config` (global) and `private_dot_ssh/config.d/*` (per host).

| Setting | Value |
|---|---|
| `KexAlgorithms` | `mlkem768x25519-sha256`, `sntrup761x25519-sha512` (PQ hybrid only, no classical fallback) |
| `Ciphers` | `chacha20-poly1305@openssh.com`, `aes256-gcm@openssh.com` |
| `MACs` | `hmac-sha2-512-etm@openssh.com`, `hmac-sha2-256-etm@openssh.com` |
| `HostKeyAlgorithms` | PQ hybrids (`ssh-mldsa87-p384`, `ssh-mldsa44-ed25519`, and certs), then NIST P-384/P-521 (`ecdsa-sha2-nistp384`/`nistp521`), then `rsa-sha2-512`/`rsa-sha2-256`, then `ssh-ed25519` as temporary compatibility fallback. No SHA-1 `ssh-rsa`, no P-256. |
| User keys | Currently Ed25519 (`id_ed25519_sk` for GitHub, `vm_ed25519` for `pve01`) — slated for migration off Ed25519 |

Per-host exceptions:

- `pve01` (`config.d/homelab`) additionally allows `ecdh-sha2-nistp384,ecdh-sha2-nistp521` as classical fallback (replacing `curve25519-sha256`), because PQ support of that server is unverified. Remove the fallback once it is confirmed to support ML-KEM.
- `github.com` (`config.d/github`) is PQ-only for KEX. Verified on 2026-12-06 that GitHub accepts both `mlkem768x25519-sha256` and `sntrup761x25519-sha512`.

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

Hosts that only offer classical KEX need an explicit entry, because the global setting rejects them. Prefer NIST P-384/P-521 over `curve25519-sha256` or `ecdh-sha2-nistp256`:

```sshconfig
Host legacy-host
  KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha512,ecdh-sha2-nistp384,ecdh-sha2-nistp521
```

Keep PQ algorithms first so PQ is negotiated whenever available.

### PQ signatures and Ed25519 migration

OpenSSH 10.7 supports both `ssh-mldsa87-p384` (ML-DSA-87 + NIST P-384) and `ssh-mldsa44-ed25519` (ML-DSA-44 + Ed25519), switched `ssh-keygen`'s default key type to ECDSA P-384, and added FIDO2 ES384 support (`sk-ecdsa-sha2-nistp384@openssh.com`).

- **Host keys:** `ssh-mldsa87-p384*` and `ssh-mldsa44-ed25519*` are enabled at the top of `HostKeyAlgorithms`, followed by P-384/P-521 and RSA-SHA2. Remove the trailing `ssh-ed25519*` fallback once all target hosts offer ML-DSA, P-384/P-521, or RSA-SHA2 and `known_hosts` entries are updated.
- **User keys (`vm_ed25519`, `id_ed25519_sk`):**
  - For `pve01` (homelab): migrate to `ssh-mldsa87-p384` once the server runs OpenSSH ≥ 10.7, or use ECDSA P-384 (`ssh-keygen -t ecdsa -b 384`) as an interim key.
  - For `github.com`: GitHub does not yet accept ML-DSA user keys (check `server-sig-algs` in `ssh -v` periodically). As an interim step off Ed25519, test `sk-ecdsa-sha2-nistp384@openssh.com` (if supported by both the FIDO2 token and GitHub) or use ECDSA P-384 / RSA ≥ 3072-bit.

## GnuPG

### Current state

Configured in `private_dot_gnupg/gpg.conf`.

- Preferences: `SHA512 SHA384 SHA256 AES256 ZLIB Uncompressed`
- Legacy algorithms rejected: `weak-digest SHA1`, `disable-cipher-algo 3DES|IDEA|CAST5`. Old files encrypted with these can no longer be decrypted; remove the lines if needed.
- Strong S2K settings (SHA512, AES256, max count).

Key `5B27 0D6B 6BBD 7FC9 86EB 6BD5 9BEE 9280 430E 33B0` (primary key is offline, `sec#`):

| Subkey | Algorithm | Usage | Expires |
|---|---|---|---|
| `CC475A552C299D3B` | Ed25519 | Sign (YubiKey 5 NFC) | 2028-06-24 |
| `4796CEF4BD35A2B7` | Curve25519 (cv25519) | Encrypt (classical fallback, YubiKey 5 NFC) | 2028-06-24 |
| `964C06AD8D138ACB` | Ed25519 | Authenticate (SSH via gpg-agent, YubiKey 5 NFC) | 2028-06-24 |
| `B6FB76668713F58E` | Kyber-768 + Curve25519 (`ky768_cv25519`) | Encrypt (PQ hybrid, software key; added 2026-12-07) | 2028-12-06 |

Encryption is **post-quantum protected** for PQ-capable senders via `ky768_cv25519` (`B6FB76668713F58E`), while the classical components remain affected by the 2026-12-30 USG/NIST guidance:

- The legacy `cv25519` encryption subkey (`4796CEF4BD35A2B7`) is still active as a fallback for non-PQ senders and should be retired or replaced (e.g. with `nistp384`) before 2027-12-31.
- The primary (`[C]`), signing (`[S]`), and authentication (`[A]`) keys use `Ed25519`, which is slated for accelerated migration (NIST: disallowed after 2027-12-31).

### Migration plan: add a PQ encryption subkey

> [!NOTE]
> Completed on 2026-12-07: subkey `B6FB76668713F58E` (`ky768_cv25519`, expires `2028-12-06`) is active in `~/.gnupg`. The procedure below is kept as reference for future rotations.

GnuPG 2.5.24 supports ML-KEM (Kyber) hybrid encryption subkeys such as `ky768_cv25519` (ML-KEM-768 + X25519) and `ky1024_cv448` / `ky1024_bp384` (plus RFC-9980 mode via `--allow-9980`). ML-DSA signatures are not yet available in GnuPG; if ML-DSA is not ready before the 2027-12-31 deprecation deadline, plan a full key rotation of the primary key and `[S]`/`[A]` subkeys to `nistp384`, `nistp521`, or `rsa4096` as an interim bridge (and update `default-key` in `gpg.conf`, `gpg_keyid` in `.chezmoi.toml.tmpl`, and `signing.key` in `dot_config/jj/config.toml`).

> [!WARNING]
> GnuPG 2.5.x is the development branch. Not all software can use PQ keys: older GnuPG, Thunderbird, ProtonMail, Sequoia and others may not support them. Keep a classical encryption subkey only as long as needed for correspondents without PQ support, and plan to retire `cv25519` (or replace the classical fallback with `nistp384`) before 2027-12-31.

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

Expected result: `sec#` (primary key not present) and all secret subkeys (`[S]`, `[E]` cv25519, `[A]`, and `[E]` `ky768_cv25519` `B6FB76668713F58E`). If it shows `sec` without `#`, the primary key was imported by mistake. Remove the secret keys with `gpg --delete-secret-keys <FPR>` and import `sub_priv.asc` again.

If a backup has no `sub_priv.asc` (created without it), extract the subkeys first: import `pub.asc` and `priv.asc` into a temporary `GNUPGHOME` (see steps 1-2 of the [Migration plan](#migration-plan-add-a-pq-encryption-subkey)), run `gpg --armor --export-secret-subkeys <FPR> > sub_priv.asc` there, and import that file as above.

To restore the **full** key (for example for the PQ migration), follow steps 1-2 of the [Migration plan](#migration-plan-add-a-pq-encryption-subkey) instead.

### Open decisions

- Whether to retire the `cv25519` encryption subkey (`4796CEF4BD35A2B7`) now or replace the classical fallback with `nistp384` until all correspondents support PQ.
- Whether to rotate the `Ed25519` primary/signing/auth keys to `nistp384`/`nistp521` (interim) now or wait to see if GnuPG adds ML-DSA support well ahead of 2027-12-31.
- YubiKey 5 NFC (`scdaemon.conf`, firmware `5.2.7`): the `ky768_cv25519` subkey (`B6FB76668713F58E`) stays a software key because YubiKey 5 does not support ML-KEM (OpenPGP 3.4 on FW 5.2.7 supports `nistp384`, `nistp521`, and `rsa4096` for classical slots).

## Review checklist (periodic)

- [ ] `ssh -V` / `gpg --version` current; new PQ algorithms available (especially ML-DSA in GnuPG)?
- [ ] `pve01` and other hosts: PQ KEX supported now? Remove the `ecdh-sha2-nistp384,ecdh-sha2-nistp521` fallbacks.
- [ ] Migrate SSH user keys (`vm_ed25519`, `id_ed25519_sk`) off Ed25519 (`ssh-mldsa87-p384` where supported, otherwise `ecdsa-sha2-nistp384` / `sk-ecdsa-sha2-nistp384@openssh.com`).
- [ ] Remove the trailing `ssh-ed25519*` fallback from `HostKeyAlgorithms` once target hosts offer ML-DSA, P-384/P-521, or RSA-SHA2.
- [x] GnuPG: add PQ encryption subkey (`B6FB76668713F58E`, `ky768_cv25519`, added 2026-12-07).
- [ ] GnuPG: phase out `cv25519` (`4796CEF4BD35A2B7`) and plan rotation off `Ed25519` before 2027-12-31.
- [ ] Key expiry (`2028-06-24` primary/classical subkeys, `2028-12-06` PQ subkey): extend or rotate, ideally to PQ (ML-KEM + ML-DSA) or `nistp384`/`nistp521` interim.
