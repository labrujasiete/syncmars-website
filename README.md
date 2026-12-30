<p align="center">
  <img src="assets/syncmars-logo.png" alt="SyncMars logo" width="128" height="128">
</p>

<h1 align="center">SyncMars</h1>

<p align="center"><strong>Privacy like it's another planet.</strong></p>

<p align="center">
  <a href="https://github.com/labrujasiete/syncmars-website/raw/main/downloads/SyncMars-v1.2.6.apk"><strong>Download APK (v1.2.6)</strong></a>
  &middot;
  <a href="#verify-the-download">Verify SHA-256</a>
  &middot;
  <a href="https://labrujasiete.github.io/syncmars-website/">Website</a>
</p>

<p align="center">Android 7.0+ (API 24) &middot; 56.2 MB &middot; No account required &middot; Updated December 29, 2026</p>

SyncMars is an offline encrypted vault for Android. Keep photos, videos, PDFs, and personal documents locked on your device with AES-256-GCM encryption and two separate PIN-protected spaces.

## Vault specification

| Property | Value |
| --- | --- |
| **Encryption** | `AES-256-GCM` |
| **Key derivation** | `PBKDF2-HMAC-SHA256` |
| **Iterations** | `210,000` |
| **Network access** | None (no internet permission) |
| **Cloud backup** | Disabled in manifest |
| **Vault spaces** | 2 isolated databases |

## Built for quiet, local control

Every file is encrypted before it is written to storage. There are no servers, no telemetry, and no background sync.

### Two independent vaults behind one lock screen

SyncMars maintains two completely separate encrypted spaces for dual-space plausible deniability. Space 1 unlocks with your primary PIN or device biometrics. Space 2 uses its own SQLite database and 256-bit master key, and unlocks exclusively with a second PIN entered on the numeric keypad, never with biometrics.

| Space | Unlocks with | Database |
| --- | --- | --- |
| **Space 1 · Primary** | PIN 1 or biometrics | `vault_s1.db` |
| **Space 2 · Secondary** | PIN 2 only (no biometrics) | `vault_s2.db` |

### Offline by manifest

SyncMars declares no `INTERNET` permission in its Android manifest and disables system auto-backup (`allowBackup=false`). Your files never leave the device unless you export a backup yourself.

### 256-bit local encryption

Each file and thumbnail is encrypted with `AES-256-GCM` and a fresh 12-byte random nonce. Master keys are wrapped using `PBKDF2-HMAC-SHA256` and stored in platform secure storage.

### Media & document organization

Store images, videos, PDFs, and general documents inside folders. Pin favorite folders, assign custom cover images, and view encrypted media directly inside the app.

### Portable encrypted backups

Export any space into a single password-protected `.syncmars` archive (`SMBK0001`). Backups stream one file at a time to handle large vaults and can be restored on another device.

## Download SyncMars for Android

Install the signed release APK directly. No Play Store account or tracking SDKs involved.

| Release | Details |
| --- | --- |
| **File** | [SyncMars-v1.2.6.apk](https://github.com/labrujasiete/syncmars-website/raw/main/downloads/SyncMars-v1.2.6.apk) |
| **Version** | 1.2.6 |
| **Updated** | December 29, 2026 |
| **Size** | 56.2 MB |
| **Requires** | Android 7.0+ |

After downloading, open the APK on your Android device and allow installation from your browser or file manager if prompted.

### Verify the download

SHA-256 checksum:

```text
8168d7b4a2813b6cb42ea5dcd1853f46a1c34b211044632fd823c69c2a8b91c3
```

On macOS or Linux, compare it with the output of:

```bash
shasum -a 256 SyncMars-v1.2.6.apk
```
