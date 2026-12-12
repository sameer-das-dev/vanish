<div align="center">

# 👻 Vanish

**Ephemeral peer-to-peer messenger. Chats live in memory, then disappear.**

💻 Developed by **Sameer Das** · 📅 December 12, 2026

![React](https://img.shields.io/badge/React_19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![WebRTC](https://img.shields.io/badge/WebRTC-333333?style=for-the-badge&logo=webrtc&logoColor=white)

[🔗 Live Demo](TODO_ADD_YOUR_LIVE_LINK)

</div>

---

## 📸 Screenshots
<img width="1864" height="965" alt="screencapture-file-C-Users-Sameer-OneDrive-Documents-ALL-MY-PROJECTS-GITHUB-PUSHED-ALL-PROJECTS-SORCE-CODES-e2e-dist-index-html-2026-12-12-17_47_03" src="https://github.com/user-attachments/assets/660adeca-8cfa-412b-890e-1ff8cb8c7207" />
<img width="1864" height="972" alt="screencapture-file-C-Users-Sameer-OneDrive-Documents-ALL-MY-PROJECTS-GITHUB-PUSHED-ALL-PROJECTS-SORCE-CODES-e2e-dist-index-html-2026-12-12-17_51_55" src="https://github.com/user-attachments/assets/89003253-95fc-4b61-8486-4d7bcd8f5e1a" />

## ✨ About

Vanish is a privacy-focused messenger that runs in your browser. Messages travel directly between devices over WebRTC, are never stored on a message server, and are kept in memory only. Close the app and the conversation is gone.

## 🚀 Features

- 💬 **Direct P2P chat**: messages go straight from device to device
- 📞 **Voice calls** and 🎙️ **voice messages**
- 📷 **QR pairing**: connect by scanning a code, no accounts needed
- 👥 **Temporary groups** that expire automatically, with message timers
- 📊 **Polls** and ❤️ **reactions**
- 📎 **File transfer** for images, PDFs, and videos, verified with SHA-256
- 🔒 **PIN lock** with brute-force lockout
- 🙈 **Privacy curtain** and 🧨 **panic wipe**
- ✅ **Safety codes** (60 digits) to verify who you are talking to
- 🖼️ **EXIF stripping** from shared images
- 🌗 **Light, Dark, and AMOLED** themes

## 🔐 Privacy & Security

| Area | How it works |
| --- | --- |
| Transport | WebRTC data channels, encrypted with DTLS |
| Messages | Kept in memory only, not saved to disk |
| PIN lock | PBKDF2-SHA256, 210,000 iterations |
| Identity check | Safety codes derived from connection fingerprints |
| Image privacy | EXIF metadata removed before sending |

**Please note:**
- Vanish uses the public PeerJS broker and Google STUN servers to help devices find each other. Message content does not pass through them, but they can see connection metadata such as peer IDs and IP addresses.
- No TURN relay is included, so some strict networks may block connections.
- Your anonymous user ID and blocked list are stored in the browser's `localStorage`.
- This is a personal/learning project and has **not** been independently security audited. Do not rely on it for high-risk situations.

## 🛠️ Tech Stack

React 19 · TypeScript · Vite · Tailwind CSS 4 · PeerJS (WebRTC) · Motion · Lucide Icons · qrcode · jsQR · pdf.js

## 📦 Getting Started

**Prerequisites:** [Node.js](https://nodejs.org/) 18 or higher

```bash
# Clone the repository
git clone https://github.com/sameer-das-dev/vanish.git
cd vanish

# Install dependencies
npm install

# Start the dev server (http://localhost:3000)
npm run dev
```

Build for production:

```bash
npm run build
npm run preview
```

> Camera and microphone access are needed for QR scanning and voice calls, and browsers require **HTTPS** (or `localhost`) for this.

## 📁 Project Structure

```
src/
├── App.tsx
├── components/    # ChatRoom, GroupsView, ConnectView, VoiceCallUI, SecurityOverlays...
├── lib/           # p2pEngine, crypto, videoColorCorrection, pdfRenderer
└── types/         # Shared TypeScript types
```

## 🗺️ Roadmap

- [ ] TURN relay support for strict networks
- [ ] Application-layer end-to-end encryption
- [ ] Self-hosted signaling option
- [ ] Independent security review

## 👨‍💻 Developer

**Sameer Das**
- GitHub: [@sameer-das-dev](https://github.com/sameer-das-dev)
- Email: [contactsameerdas73@gmail.com](mailto:contactsameerdas73@gmail.com)
- Published: December 12, 2026

## 📄 License

Distributed under the MIT License. © 2026 Sameer Das

---

<div align="center">

⭐ If you like Vanish, please give it a star! ⭐

</div>
