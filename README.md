# P2Drop

Direct browser-to-browser transfer of files, folders, and text—with no intermediary servers, no sign-up, and no file size limits.

**Try it now:** [https://p2drop.pages.dev](https://p2drop.pages.dev)  
**Current version:** `v1.0.0`

---

## What is P2Drop

**P2Drop** lets you send files of any size directly from one device to another—**Mobile to PC, PC to Mobile, Mobile to Mobile, or PC to PC**—using only your browser.

Unlike traditional cloud services, your files **are never uploaded to or stored on any server**. Transfers happen directly between connected devices with end-to-end encryption and automatic integrity verification.

---

![Room](./screenshots/01-room.png)

## How it works

1. **Create a room:** Choose your desired access level and instantly generate a QR Code, direct link, or 6-digit code.
2. **Connect the other device:** Scan the QR Code with your camera, open the shared link, or enter the 6-digit code.
3. **Share on demand:** Add files, entire folders, or send messages and links in the live chat. Nothing is downloaded automatically—each participant chooses exactly what they want to download.

---

## Key Features

- **No file size limit:** Send everything from lightweight documents to multi-gigabyte videos and backups directly to the destination device's storage.
- **Send entire folders:** Drag and drop or select a full folder; it is automatically packaged into a `.zip` file during transfer while preserving the entire subfolder structure.
- **Batch download ("Download all"):** When there are multiple files in the room, choose between downloading everything packaged in a single `.zip` (ideal for mobile devices) or downloading the files individually in sequence.
- **Preview before downloading:** View thumbnails and previews of images and videos before deciding to download the original file in full resolution.
- **Chat and quick text sharing:** Share links, passwords, or text snippets in the same session with 1-click copy. Chat history exists only during the active session.
- **3 room security levels:**
  - **Open:** Direct entry via code, link, or QR Code, with host control over identification (free choice, required name, or anonymous nickname).
  - **Protected:** Requires a name and a password set by the host.
  - **Waiting Room:** Requires a name, password, and manual host approval before granting access.
- **Full host control:** Change the room mode in real time, approve or decline entry requests, and remove participants at any time.
- **Connection resilience:** Automatic reconnection with download resumption during network drops, plus a persistent room URL.
- **Cross-platform and installable (PWA):** Works on Chrome, Edge, Firefox, and Safari (Android, iOS, Windows, macOS, and Linux), with support for **Portuguese, English, and Spanish**.

---

## Privacy and Security

- **Peer-to-peer (P2P) transfer:** Files travel directly between connected browsers and are never stored in the cloud.
- **End-to-end encryption:** Files, thumbnails, and chat messages are encrypted before leaving the source device.
- **Automatic integrity verification:** Every received file is automatically verified at the end of the transfer to ensure it arrived identical to the original.
- **No accounts or file tracking:** No login, registration, or personal data submission required. When the room is closed, all temporary session data is discarded.

---

## Network Compatibility

Direct connections work on most home Wi-Fi and mobile networks (4G/5G). On corporate networks with strict firewalls that block direct peer-to-peer connections, connecting devices to a standard or alternative Wi-Fi network is recommended.

---

## Feedback and Issues

This public repository is intended for showcasing the project, maintaining version history, and communicating with users.

Found an issue or have a suggestion for improvement? Open an **Issue** in this repository describing your device, the browser used, and the observed behavior.
