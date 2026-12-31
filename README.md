# EridiumX

**Portable desktop application for Windows x64 and Linux x64.** No separate Java installation is required.

Encrypt files and messages, manage passwords and authenticator codes, or move a file to your phone by scanning a QR code. Local tools work offline. Secure Share, Quick Share, Rooms and vault sync use a compatible server.

| Download | Where to find it |
| --- | --- |
| [**Desktop app**](https://github.com/Xadrian54/EridiumX/releases/latest) | Under **Assets**, choose the Windows ZIP or Linux TAR.GZ for x64. |
| [**Browser extension ZIP**](https://raw.githubusercontent.com/Xadrian54/EridiumX/main/eridium-autofill-0.7.0.zip) | Find the latest `eridium-autofill-X.Y.Z.zip` in the [repository root](https://github.com/Xadrian54/EridiumX/tree/main), outside the desktop releases. |

[Desktop setup](#desktop-app) | [Tools](#tools) | [Encryption formats](#choosing-an-encryption-format) | [Browser extension](#eridium-for-watchparty-and-auto-fill) | [Release history](https://github.com/Xadrian54/EridiumX/releases)

## Desktop app

Extract the entire archive into a fresh folder. Keep the executable, the `lib` folder and the other supplied files together. Before upgrading, back up your vaults and private identities. Keep your previous copy until you have opened the new app and checked your data.

| Platform | Launch |
| --- | --- |
| Windows x64 | Open `EridiumX.exe` in the extracted `EridiumX` folder. |
| Linux x64 | Open a terminal in the extracted `EridiumX` folder and run `./EridiumX`. If the executable bit was lost during extraction, run `chmod +x EridiumX` first. |

Earlier macOS builds remain in the [release history](https://github.com/Xadrian54/EridiumX/releases).

### Language

On first launch, EridiumX uses your system language if supported. Use the flag beside **Reset** to search for a language by name or code. Your selection takes effect immediately and is saved for future sessions.

The 20 options are Arabic, Bengali, Chinese (Simplified and Traditional), Dutch, English, French, German, Hindi, Indonesian, Italian, Japanese, Korean, Polish, Portuguese (Brazil), Russian, Spanish, Turkish, Ukrainian and Vietnamese.

## Tools

| Area | What you can do |
| --- | --- |
| Files and messages | Encrypt with a password or contact card, sign and verify OpenPGP messages, or change the recipient of supported encrypted files. |
| Passwords and 2FA | Generate passwords and passphrases, store logins, notes and cards in encrypted vaults, and manage TOTP codes. |
| Authenticator | TOTP in a standalone encrypted file or a separately protected vault section, QR/setup import and timed locking. |
| Vault sync | Optional bidirectional encrypted sync, offline-change detection, explicit conflict handling and bounded server backups. |
| Sharing and Rooms | Inspect Secure Share links, exchange files through Quick Share, chat in encrypted Rooms or open a Watchparty invitation in your preferred browser. |
| Wi-Fi Transfer | Send or receive one file through a phone browser on the same Wi-Fi network or hotspot. [How to connect](#local-transfers) |
| LocalSend | Local network discovery, manual IP entry, file selection, HTTPS transfer, progress and cancellation. Compatible with [LocalSend: Transfer Files](https://play.google.com/store/apps/details?id=org.localsend.localsend_app). |
| SSH and TLS | Generate and convert SSH keys, compare fingerprints, inspect certificates and request Let’s Encrypt certificates for domains you control. |
| Bookmarks and favorites | Import and export browser bookmarks as HTML. Save bookmarks and share favorites in separate encrypted `.sepass` files. |
| QR codes and capture | Create and scan QR codes and barcodes, recognize printed text and extract redemption codes from images, screen regions or clipboard content. [Keyboard shortcuts](#keyboard-shortcuts) |
| Utilities | Recover supported password-protected files from remembered details, inspect bundled libraries and more. |
| Recovery | Masks, dictionaries, typo variations and remembered characters with optional positions, with resumable searches for supported encryption profiles. |
| Convert | Images to PDF with page ordering, and Office to PDF through an installed LibreOffice instance. |
| Shredder | Overwrite selected files and folders with configurable patterns and pacing. |
| Color Tool | Independent color selection and copyable HEX/RGB/sRGB output, including conversion of Display P3 input to sRGB. |
| Design / Settings | Customize themes, category accents and keyboard shortcuts, reorder areas, manage separate windows and import or export configurations. |

### Keyboard shortcuts

Customize keyboard shortcuts under **Design / Settings**. You can reassign or disable individual shortcuts, identify conflicting assignments and restore the defaults. Changes take effect immediately, and tooltips reflect the current assignments.

| Default shortcut | Action |
| --- | --- |
| `Ctrl+K` | Open an area in the main window, including hidden areas. |
| `Ctrl+Shift+K` | Open an area in a separate window, including hidden areas. |
| `Ctrl+Shift+Q` | Scan a QR code or barcode from a selected screen region. |
| `Ctrl+Shift+E` | Capture a redemption code while the scanner or compact window is focused. |
| `Ctrl+Shift+V` | Recognize a redemption code from the clipboard. |

Press `Esc` or right-click to cancel a screen selection.

### Tab management

To open a tab in a separate window, hold the right mouse button and drag it above the tab bar. Alternatively, hold the left mouse button for about 0.7 seconds before dragging.

## Local transfers

**Wi-Fi Transfer** works without a phone app or internet connection. Connect both devices to the same Wi-Fi network or hotspot, choose the computer’s adapter and select a file to send or a folder to receive it in. Scan the QR code and [check the certificate](#notes). Invitations expire after ten minutes. Downloads can be retried until the session ends. One successful upload of up to 2 GiB closes a receiving session.

**LocalSend** supports discovery and multiple files. For manual connections, enter the other device’s local IPv4 address and listening port, usually `53317`. Enable encryption in the [companion app](https://play.google.com/store/apps/details?id=org.localsend.localsend_app).

## Text recognition (OCR)

EridiumX uses Tesseract OCR to recognize printed text and redemption codes from images and selected screen regions. Recognition runs locally without uploading image content to an external service.

English, German and Japanese are included. Another 17 language models can be downloaded and verified individually.

EridiumX automatically detects supported Tesseract installations and checks the required language data before recognition. You can also select a custom executable, manage language models and check for Tesseract updates independently of EridiumX.

## Choosing an encryption format

- **Password** uses Secure Share v5 with `Argon2id` and `AES-256-GCM`. Share the password separately.
- **HPKE** uses a contact’s public card or a recipient key. Anyone with a link containing its opening key can use it while the share is available. To separate the two, send the key through a different channel.
- **OpenPGP** supports encryption and digital signatures. Verify the recipient’s public key fingerprint and check that their software supports the chosen profile.

<details>
<summary>OpenPGP profiles and compatibility with older X-Wing content</summary>

### OpenPGP v6

| Encryption | Digital signatures |
| --- | --- |
| `ML-KEM-768 + X25519` | `ML-DSA-65 + Ed25519` |
| `ML-KEM-1024 + X448` | `ML-DSA-87 + Ed448` |

Classical NIST and Brainpool profiles remain available for interoperability.

### HPKE identities and older X-Wing content

**Existing X-Wing content** (`ML-KEM-768 + X25519`) can still be opened with the original identity and its password or the original recipient key, depending on how the content was encrypted. Keep those credentials for as long as you need access to older files and messages.

**New HPKE exchanges** support two encryption profiles:
- `ML-KEM-768 + P-256` with `ML-DSA-65` for compact identities.
- `ML-KEM-1024 + P-384` with `ML-DSA-87` as the default profile.

Existing P-384 identities remain usable. The compact HPKE text format and P-256 profile require EridiumX v1.9.0 or later.
When upgrading from X-Wing, create a new identity and share its updated public contact card. Keep the password-protected private identity file on your device.

</details>

## Notes

- **Desktop updates** are optional. Click the version number to check GitHub manually or change the daily startup check. Download and extract the complete desktop archive to upgrade. Use the accompanying `SHA256SUMS.txt` to check the downloaded archive.
- **Components** lists the library versions and checksums recorded when the app was built. You can compare versions with Maven Central and verify separately downloaded JARs. Downloading a JAR does not change the libraries in the running app. For publisher verification, supply a trusted OpenPGP public key and check its fingerprint independently.
- **Vault sync** requires a compatible backup service and session approval. Keep the server address, backup ID and token accessible outside the vault. Retain the master password for each backup you need to restore.
- **Share favorites** remain in memory until cleared or closed unless saved as an encrypted file. Links you copy or open can remain in clipboard or browser history.
- **Translations** are available in beta. Some labels, log entries and messages may be inaccurate or appear in another language.
- **Wi-Fi Transfer** uses a temporary self-signed HTTPS certificate. Your browser may display a warning. Compare the certificate’s SHA-256 fingerprint with the one shown in EridiumX before continuing. If you cannot verify a match, cancel the transfer.
- **Redemption codes** are captured only when you start a scan. EridiumX does not continuously monitor your screen or redeem codes automatically. You can enable automatic copying when exactly one code is found.
- **Recovery** depends on the encryption profile. Unencrypted recovery checkpoints contain search inputs.
- **Shredder** overwrites selected files. SSD wear levelling, snapshots and backups may retain copies.
- **Document conversion** from Office formats to PDF requires LibreOffice.
- **Text recognition (OCR)** runs locally using Tesseract. English, German and Japanese language models are included. Additional language models can be downloaded individually through Components.
  - **Windows:** Tesseract is bundled with the desktop application. No separate installation is required.
  - **Linux:** EridiumX uses the system-installed Tesseract OCR engine. Install `tesseract-ocr` on Ubuntu, Debian or Zorin OS, or `tesseract` on Fedora and Arch Linux.
  - **QR and barcode scanning** works independently of Tesseract.
- **Video encoding** requires a local FFmpeg executable with the corresponding codecs. FFmpeg can be selected manually or placed alongside EridiumX without modifying the system PATH.

<details>
<summary>SSH and Let’s Encrypt setup</summary>

Ed25519 is the default SSH key type. Public key conversion supports OpenSSH, RFC 4716 and PEM/SPKI. Private key export supports encrypted OpenSSH (AES-256-CTR with 100 bcrypt KDF rounds) and PKCS#8 (AES-256-CBC with PBKDF2). PuTTY PPK conversion is unavailable.

For Let’s Encrypt, use a public domain whose DNS records you can edit. List the base domain and wildcard separately if you need both. Test DNS-01 validation in staging before requesting a production certificate. Staging certificates are for testing only.

Production issuance requires accepting the subscriber agreement. Public certificate names appear in Certificate Transparency logs. Keep the ACME account file and password safe. The exported server key has a separate password. Installation and renewal are manual.

</details>

---

## Eridium for Watchparty and Auto-fill

Download the current `eridium-autofill-X.Y.Z.zip` from the [repository root](https://github.com/Xadrian54/EridiumX/tree/main). Extract it, open **Extensions** in a Chromium-based browser, enable **Developer mode** and choose **Load unpacked**. Select the folder containing `manifest.json` and keep it in place.

**Watch together.** Open a guest invitation in your browser. YouTube, Twitch and supported video files play on the party page. For Prime Video, Netflix or a supported embedded player, open the title with your own provider access and connect the player tab through the extension. Each participant streams from the provider. Watchparty works independently of the desktop app.

**Fill a login.** Pair the extension with EridiumX to use vault logins and authenticator codes. Choose click-to-fill, field detection when opening the popup, or off. Auto-fill and Watchparty have separate controls.

---

## Support

### Reporting a problem

1. Open **Design / Settings** and enable **Diagnostics** beside the theme controls. In German, look for **Diagnosemodus**.
2. Repeat the action that failed. Open **Error log** (**Fehlerprotokoll**) and select **Copy**.
3. Review the report before sharing. Include the app version, operating system, steps to reproduce the issue and what you expected to happen. Remove passwords, keys, authenticator seeds, private links and personal data.

Some errors may leave no report. **Clear**, disabling diagnostics or exiting the app clears the in-memory reports.

Application source is maintained privately. This repository provides public release packages and documentation. `SecureExtended` remains the internal name in some paths and formats.

[Project website](https://eridium.xyz)

## License

Starting with version 1.8.1, EridiumX is distributed under the
[EridiumX License](LICENSE).

Previous releases remain subject to their original licensing terms.
Third-party components retain their respective licenses.
