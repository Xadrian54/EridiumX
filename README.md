# EridiumX

EridiumX is a portable desktop app for encrypting files and messages, managing passwords and authenticator codes, and transferring files over a local network. Local tools work offline. Sharing, Rooms and vault sync use a compatible Secure Share server.

| Download | Where to find it |
| --- | --- |
| [**Desktop app**](https://github.com/Xadrian54/EridiumX/releases/latest) | Choose the archive for Windows, Linux or macOS under **Assets**. Java is included. |
| [**Browser extension ZIP**](https://raw.githubusercontent.com/Xadrian54/EridiumX/main/eridium-autofill-0.6.1.zip) | You can also find the latest `eridium-autofill-X.Y.Z.zip` directly in the [repository root](https://github.com/Xadrian54/EridiumX/tree/main). |

[Desktop setup](#desktop-app) | [Tools](#tools) | [Encryption formats](#choosing-an-encryption-format) | [Browser extension guide](#eridium-for-watchparty-and-auto-fill) | [Release history](https://github.com/Xadrian54/EridiumX/releases)

---

## Desktop app

This guide covers **EridiumX v1.2.0**. Check the version on the download page before choosing an encryption profile.

### Getting started

Extract the entire archive and keep the bundled runtime and libraries together. Before upgrading, make a separate copy of your vaults.

| Platform | Launch |
| --- | --- |
| Windows x64 | Run the included executable. |
| Linux x64 | Run the included launcher. |
| macOS Apple silicon | Open the included app. |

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
| LocalSend | Local network discovery, manual IP entry, file selection, HTTPS transfer, progress and cancellation. Compatible with [LocalSend: Transfer Files](https://play.google.com/store/apps/details?id=org.localsend.localsend_app). |
| Rooms / Party | Encrypted Room chats with unread indicators. Open standalone guest invitations in the browser and profile of your choice. |
| QR / Barcodes | Scan codes from images, the clipboard or a screen selection. Export QR designs as PNG or SVG. QR Premium supports password-protected messages, short OpenPGP messages that fit the code, and existing Secure Share links for HPKE content. |
| Redemption codes | Find codes with three to five groups of five characters, review unique matches, copy a code and open Steam’s activation page. Reading printed text from an image or game window requires local Tesseract OCR with English language data. |
| Recovery | Masks, dictionaries, typo variations and remembered characters with optional positions, with resumable searches for supported encryption profiles. |
| Convert | Images to PDF with page ordering, and Office to PDF through an installed LibreOffice instance. |
| Shredder | Overwrite selected files with configurable patterns and pacing. |
| Color Tool | Independent color selection and copyable HEX/RGB/sRGB output, including conversion of Display P3 input to sRGB. |
| Design / Settings | Visual theme editing, individual category accents, configuration import/export, reorderable areas and separate windows. |

## Choosing an encryption format

| If you want to | Choose | What the recipient needs |
| --- | --- | --- |
| Protect a file, text or QR message with a password | Secure Share v5 (`Argon2id` and `AES-256-GCM`) | The password, shared separately. |
| Send to a regular contact | HPKE with their public contact card | Their matching private identity and its password. |
| Send to someone without a contact card | HPKE with a recipient key | The recipient key and the encrypted content. In Secure Share, the key can travel separately or in the link. |
| Exchange encrypted messages or verify signatures with other OpenPGP users | OpenPGP | A compatible OpenPGP application and the corresponding private key for decryption or public key for verification. |

Anyone with a link that includes its opening key can use it while the share is available. To keep the link and key separate, send the key through a different channel.

### OpenPGP v6

When creating a key pair, choose a profile supported by the person you exchange messages with. Each hybrid profile pairs an encryption key with a signing key.

| Encryption | Digital signatures |
| --- | --- |
| `ML-KEM-768 + X25519` | `ML-DSA-65 + Ed25519` |
| `ML-KEM-1024 + X448` | `ML-DSA-87 + Ed448` |

Classical NIST and Brainpool profiles are also available. Check the recipient’s public key fingerprint before encrypting sensitive content.

### HPKE identities and older X-Wing content

New EridiumX identities use `ML-KEM-1024 + P-384` for encryption and `ML-DSA-87` for signatures. Share the public contact card and keep the password-protected identity file private. For new Room contact invitations, both participants need updated contact cards.

**Upgrading from X-Wing?** Keep your original identity files, passwords and recipient keys. You need them to open older `ML-KEM-768 + X25519` content. To change recipients, open the re-encryption tool and select a new contact card or generate a new recipient key.

## Storage and synchronization

Vaults use Argon2id and authenticated AES-256-GCM encryption. Local saves retain the preceding revision in an encrypted `.bak` file. Server sync and backups require the matching backup extension and explicit session approval. Keep the server address, backup ID and dedicated token accessible outside the vault.

The server applies a 64-snapshot retention policy alongside storage quotas. Restore a selected snapshot with its corresponding master password. Conflicting vault versions require a decision rather than silent replacement.

LocalSend works over a shared local network, including a suitable hotspot. Enable encryption in the companion app. Quick relay files are staged encrypted on disk, with bounded memory and cleanup. Passing an encrypted container unchanged requires a compatible decryption tool on the receiving device.

## Personalization

Use **Design / Settings** to edit colors, font size and rounding, import/export `.properties` files, and arrange areas. **Areas show/hide** beside Reset provides quick access to visibility and window controls. Closing a separate area window docks it again. Areas start docked after an app restart. Hiding Password Manager or Authenticator locks its session.

Settings export excludes passwords, tokens, vault contents and server permissions, but can contain device names and folder paths. Imported themes apply immediately, imported operating preferences after restart. Display P3 colors outside sRGB are clipped after confirmation.

---

## Eridium for Watchparty and Auto-fill

[Find the current extension ZIP in the repository root](https://github.com/Xadrian54/EridiumX/tree/main)

Extract `eridium-autofill-X.Y.Z.zip`. In a Chromium-based browser, open **Extensions**, enable **Developer mode**, choose **Load unpacked** and select the folder containing `manifest.json`. Keep that folder in place while the extension is installed.

**Watch together.** Open a guest invitation in your browser. YouTube, Twitch and supported video files play on the party page. For Prime Video, Netflix or a supported embedded player, open the title with your own provider access and connect the player tab through the extension. Each participant streams from the provider. Watchparty works independently of the desktop app.

**Manage a party.** Create a watchparty in the Secure Share panel. The host can copy a guest link directly from the party page and grant individual moderators permission to invite guests. Chat is optional, and you can attach a Room later.

**Queue episodes.** Hosts and moderators can control playback from the player overlay or extension popup and queue up to twelve episodes. Guests can suggest titles. With automatic episode opening enabled, the extension can prepare the next player on an approved domain and pause it at the beginning.

**Fill a login.** Pair the extension with EridiumX to use vault logins and authenticator codes. Choose click-to-fill, field detection when opening the popup, or off. Auto-fill and Watchparty have separate controls.

---

## Notes

Recovery compatibility depends on the encryption profile, and unencrypted recovery checkpoints contain search inputs. File overwriting cannot remove copies retained by SSD wear levelling, snapshots or backups.

For problem reports, include the version, operating system, affected workflow, error and reproduction steps. Remove passwords, keys, authenticator seeds and personal data.

Application source is maintained privately. This repository provides public release packages and documentation. `SecureExtended` remains the internal name in some paths and formats.

[Project website](https://eridium.xyz)
