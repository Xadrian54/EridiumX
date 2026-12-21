# EridiumX

EridiumX is a portable desktop app for encrypting files and messages, managing passwords and authenticator codes, and transferring files over a local network. Local tools work offline. Sharing, Rooms and vault sync use a compatible Secure Share server.

| Download | Where to find it |
| --- | --- |
| [**Desktop app**](https://github.com/Xadrian54/EridiumX/releases/latest) | Choose the archive for Windows, Linux or macOS under **Assets**. Java is included. |
| [**Browser extension ZIP**](https://raw.githubusercontent.com/Xadrian54/EridiumX/main/eridium-autofill-0.6.2.zip) | You can also find the latest `eridium-autofill-X.Y.Z.zip` directly in the [repository root](https://github.com/Xadrian54/EridiumX/tree/main). |

[Desktop setup](#desktop-app) | [Tools](#tools) | [Encryption formats](#choosing-an-encryption-format) | [Browser extension guide](#eridium-for-watchparty-and-auto-fill) | [Release history](https://github.com/Xadrian54/EridiumX/releases)

## Desktop app

### Getting started

Extract the entire archive and keep the bundled runtime and libraries together. Before upgrading, make a separate copy of your vaults.

| Platform | Launch |
| --- | --- |
| Windows x64 | Run the included executable. |
| Linux x64 | Run the included launcher. |
| macOS Apple silicon | Open the included app. |

### Language

On first launch, EridiumX uses your system language if supported. Use the flag beside **Reset** to search for a language by name or code. Your selection takes effect immediately and is saved for future sessions.

The 20 options are Arabic, Bengali, Chinese (Simplified and Traditional), Dutch, English, French, German, Hindi, Indonesian, Italian, Japanese, Korean, Polish, Portuguese (Brazil), Russian, Spanish, Turkish, Ukrainian and Vietnamese.

### Tab shortcuts

- Press `Ctrl+K` to open an area in the main window or `Ctrl+Shift+K` to open it in a separate window. Both shortcuts include hidden areas.
- To open a tab in its own window, hold the right mouse button and drag the tab above the tab bar. With the left mouse button, hold for about 0.7 seconds before dragging.

## Tools

| Area | Features |
| --- | --- |
| File / Text | Encrypt and decrypt files or text, optional ZIP compression, password generation with a saved length from 20 to 32 characters. |
| OpenPGP / Identities | Create hybrid or classical OpenPGP keys, inspect fingerprints, encrypt, decrypt, sign and verify. Manage HPKE contact cards and re-encrypt supported files or text for a new recipient. |
| Password generator | Character passwords or word passphrases, configurable character sets, and direct transfer to supported tools including QR generation. |
| Password manager | Encrypted local vaults, logins, notes, entry counts, password history, audit and additionally protected cards with optional IBAN/BIC. |
| Authenticator | TOTP in a standalone encrypted file or a separately protected vault section, QR/setup import and timed locking. |
| Vault sync | Optional bidirectional encrypted sync, offline-change detection, explicit conflict handling and bounded server backups. |
| Secure Share | Inspect metadata, retrieve encrypted content and forward supported encrypted containers unchanged to a local device. |
| Quick Share | Browser-based QR/NFC exchanges and native app reception, bounded collection counts and file expiry. Forward downloads to LocalSend or relay local receptions into an existing Quick exchange. |
| Wi-Fi Transfer | Send or receive one file through a phone browser on the same Wi-Fi network or hotspot. [How to connect](#local-transfers) |
| LocalSend | Local network discovery, manual IP entry, file selection, HTTPS transfer, progress and cancellation. Compatible with [LocalSend: Transfer Files](https://play.google.com/store/apps/details?id=org.localsend.localsend_app). |
| Rooms / Party | Encrypted Room chats with unread indicators. Open standalone guest invitations in the browser and profile of your choice. |
| QR / Barcodes | Scan codes from images, the clipboard or a screen selection. Export QR designs as PNG or SVG. QR Premium supports password-protected messages, short OpenPGP messages that fit the code, and existing Secure Share links for HPKE content. |
| Redemption codes | Capture text with `Ctrl+Shift+E` while the scanner or its compact window has focus. Review codes with three to five groups of five characters, copy them or open Steam’s activation page. |
| Recovery | Masks, dictionaries, typo variations and remembered characters with optional positions, with resumable searches for supported encryption profiles. |
| Convert | Images to PDF with page ordering, and Office to PDF through an installed LibreOffice instance. |
| Shredder | Overwrite selected files with configurable patterns and pacing. |
| Color Tool | Independent color selection and copyable HEX/RGB/sRGB output, including conversion of Display P3 input to sRGB. |
| Design / Settings | Visual theme editing, individual category accents, configuration import/export, reorderable areas and separate windows. |

## Local transfers

**Wi-Fi Transfer** works offline with a phone browser. Connect both devices to the same Wi-Fi network or hotspot. On the computer, select the network adapter and choose a file to send or a folder to receive it in. Scan the QR code with your phone and follow the [certificate guidance](#notes). Each invitation allows one successful transfer and expires after ten minutes. The computer can receive files up to 2 GiB.

**LocalSend** supports device discovery and multiple files. Enable encryption in the companion app. For manual connections, enter the other device’s local IPv4 address and its listening port, usually `53317`.

## Choosing an encryption format

| If you want to | Choose | What the recipient needs |
| --- | --- | --- |
| Protect a file, text or QR message with a password | Secure Share v5 (`Argon2id` and `AES-256-GCM`) | The password, shared separately. |
| Send to a regular contact | HPKE with their public contact card | Their matching private identity and its password. |
| Send to someone without a contact card | HPKE with a recipient key | The recipient key and the encrypted content. In Secure Share, the key can travel separately or in the link. |
| Exchange encrypted messages or verify signatures with other OpenPGP users | OpenPGP | A compatible OpenPGP application and the corresponding private key for decryption or public key for verification. |

Anyone with a link that includes its opening key can use it while the share is available. To keep the link and key separate, send the key through a different channel.


### OpenPGP v6

Hybrid encryption and signatures require compatible OpenPGP software on the receiving device. Check which profiles your contact supports before creating a key pair. Each profile below pairs an encryption key with a signing key.

| Encryption | Digital signatures |
| --- | --- |
| `ML-KEM-768 + X25519` | `ML-DSA-65 + Ed25519` |
| `ML-KEM-1024 + X448` | `ML-DSA-87 + Ed448` |

Classical NIST and Brainpool profiles are also available. Check the recipient’s public key fingerprint before encrypting sensitive content.

### HPKE identities and older X-Wing content

**Existing X-Wing content** (`ML-KEM-768 + X25519`) can still be opened with the original identity and its password or the original recipient key, depending on how the content was encrypted. Keep those credentials for as long as you need access to older files and messages.

**New HPKE exchanges** use `ML-KEM-1024 + P-384` for encryption and `ML-DSA-87` for signatures. If you are upgrading from X-Wing, create a new identity and share its updated public contact card with your contacts. Keep the password-protected private identity file on your device. Both participants need updated contact cards for new Room contact invitations.

To change recipients, open the re-encryption tool and select a new contact card or generate a new recipient key.

## Storage and synchronization

Vaults use Argon2id and authenticated AES-256-GCM encryption. Local saves retain the preceding revision in an encrypted `.bak` file. Server sync and backups require the matching backup extension and explicit session approval. Keep the server address, backup ID and dedicated token accessible outside the vault.

The server applies a 64-snapshot retention policy alongside storage quotas. Restore a selected snapshot with its corresponding master password. If vault versions conflict, choose which version to keep.

Quick relay files are staged encrypted on disk, with bounded memory and cleanup. Passing an encrypted container unchanged requires a compatible decryption tool on the receiving device.

## Personalization

Use **Design / Settings** to edit colors, font size and rounding, import/export `.properties` files, and arrange areas. **Show or hide sections** beside **Reset** provides quick access to visibility and window controls. Closing a separate area window docks it again. Areas start docked after an app restart. Hiding Password Manager or Authenticator locks its session.

Settings export excludes passwords, tokens, vault contents and server permissions, but can contain device names and folder paths. Imported themes apply immediately, imported operating preferences after restart. Display P3 colors outside sRGB are clipped after confirmation.

## Notes

- **Translations** are available in beta. Some labels, log entries and messages may be inaccurate or appear in another language.
- **Wi-Fi Transfer** uses a temporary self-signed HTTPS certificate. Your browser may display a warning. Compare the certificate’s SHA-256 fingerprint with the one shown in EridiumX before continuing. If you cannot verify a match, cancel the transfer.
- **Text recognition** from screenshots and images requires a local Tesseract installation with English language data. QR and barcode scanning works independently of Tesseract.
- **Redemption codes** are captured only when you start a scan. EridiumX does not continuously monitor your screen or redeem codes automatically. You can enable automatic copying when exactly one code is found.
- **Recovery** depends on the encryption profile. Unencrypted recovery checkpoints contain search inputs.
- **Shredder** overwrites selected files. SSD wear levelling, snapshots and backups may retain copies.

---

## Eridium for Watchparty and Auto-fill

[Find the current extension ZIP in the repository root](https://github.com/Xadrian54/EridiumX/tree/main)

Extract `eridium-autofill-X.Y.Z.zip`. In a Chromium-based browser, open **Extensions**, enable **Developer mode**, choose **Load unpacked** and select the folder containing `manifest.json`. Keep that folder in place while the extension is installed.

**Watch together.** Open a guest invitation in your browser. YouTube, Twitch and supported video files play on the party page. For Prime Video, Netflix or a supported embedded player, open the title with your own provider access and connect the player tab through the extension. Each participant streams from the provider. Watchparty works independently of the desktop app.

**Manage a party.** Create a watchparty in the Secure Share panel. The host can copy a guest link directly from the party page and grant individual moderators permission to invite guests. Chat is optional, and you can attach a Room later.

**Queue episodes.** Hosts and moderators can control playback from the player overlay or extension popup and queue up to twelve episodes. Guests can suggest titles. With automatic episode opening enabled, the extension can prepare the next player on an approved domain and pause it at the beginning.

**Fill a login.** Pair the extension with EridiumX to use vault logins and authenticator codes. Choose click-to-fill, field detection when opening the popup, or off. Auto-fill and Watchparty have separate controls.

---

## Support

For problem reports, include the version, operating system, affected workflow, error and reproduction steps. Remove passwords, keys, authenticator seeds and personal data.

Application source is maintained privately. This repository provides public release packages and documentation. `SecureExtended` remains the internal name in some paths and formats.

[Project website](https://eridium.xyz)
