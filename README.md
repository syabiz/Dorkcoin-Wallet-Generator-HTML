# 🪙 Dorkcoin Wallet Generator

> A secure, fully client-side wallet generator for **Dorkcoin (DORK)** — built for Real Dorks.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-syabiz.github.io-f0c040?style=for-the-badge&logo=github)](https://syabiz.github.io/pages/Dork-Wallet-Generator/)
[![Dorkcoin](https://img.shields.io/badge/Network-Dorkcoin%20Mainnet-28a745?style=for-the-badge)](https://dorkcoin.org)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

---

## ✨ Features

| Feature | Description |
|---|---|
| ⚡ **Generate** | Create a brand-new Dorkcoin address and private key instantly |
| 🔄 **Recover** | Restore an existing wallet from a WIF private key |
| ✨ **Vanity Address** | Search for custom addresses starting with a specific pattern |
| 📜 **Paper Wallet** | Generate a printable tri-fold A5 cold-storage paper wallet |

---

## 🔐 Security

- **100% client-side** — no data is ever sent to a server
- Keys are generated using `crypto.getRandomValues()` (browser CSPRNG)
- All cryptographic operations run in your browser using native `BigInt`
- No dependencies on external APIs for key generation
- Safe to use offline — download and open `index.html` locally

> ⚠️ **Never share your private key.** Anyone with access to it controls your funds.

---

## 🛠️ How It Works

The generator implements the full Dorkcoin key derivation pipeline from scratch in vanilla JavaScript:

```
Random 256-bit entropy
        ↓
secp256k1 EC multiplication  →  Public Key (compressed)
        ↓                               ↓
SHA-256 + RIPEMD-160           Base58Check encode
        ↓                               ↓
Version byte 0x1e              Dorkcoin Address (starts with "D")
        ↓
WIF encode (version 0x9e)  →  Private Key (starts with "Q")
```

### Network Parameters

| Parameter | Value |
|---|---|
| Public Key Version | `0x1e` (30) → Address prefix `D` |
| WIF Version | `0x9e` (158) → WIF prefix `Q` |
| Curve | secp256k1 |
| Key Format | Compressed |

---

## 📜 Paper Wallet

The Paper Wallet tab generates a printable **A5 landscape tri-fold** cold-storage card:

```
┌──────────────┬──────────────┬──────────────┐
│   PRIVATE    │    COVER     │   PUBLIC     │
│  (inner)     │  (outside)   │  (front)     │
│  WIF key     │  Logo +      │  Address +   │
│  + QR code   │  instructions│  QR code     │
└──────────────┴──────────────┴──────────────┘
        fold ↑                       ↑ fold
```

- **Print** directly via browser print dialog (A5 landscape, no margins)
- **Download PDF** using html2canvas + jsPDF
- Fold on the dotted lines — private key stays hidden inside

---

## 🚀 Getting Started

### Option 1 — Use the live version

Visit: **[https://syabiz.github.io/pages/Dork-Wallet-Generator/](https://syabiz.github.io/pages/Dork-Wallet-Generator/)**

### Option 2 — Run locally (recommended for maximum security)

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/dork-wallet-generator.git

# Open in browser — no build step required
cd dork-wallet-generator
open index.html
```

> 💡 For air-gapped use: download the repo as a ZIP, extract, and open `index.html` on an offline machine.

---

## 📁 File Structure

```
dork-wallet-generator/
├── index.html          # Main page & UI layout
├── style.css           # Main theme (Dorkcoin dark design)
├── paper-style.css     # Paper wallet card styles
├── generator.js        # Core crypto logic (secp256k1, Base58, WIF)
├── paper-js.js         # Paper wallet generation, print & PDF export
└── qrcode_min.js       # QR code renderer (bundled, no CDN required)
```

---

## 🧩 Dependencies

All dependencies are either bundled locally or loaded from trusted CDNs:

| Library | Source | Purpose |
|---|---|---|
| `qrcode_min.js` | Bundled | QR code rendering |
| `crypto-js` v4.2.0 | cdnjs | SHA256 / RIPEMD160 hashing |
| `html2canvas` v1.4.1 | cdnjs | PDF screenshot capture |
| `jsPDF` v2.5.1 | cdnjs | PDF generation |
| Bootstrap 5 | CDN | UI layout |
| Google Fonts (Rajdhani, Share Tech Mono, Exo 2) | CDN | Typography |

> The core key generation (`generator.js`) has **zero runtime dependencies** — all EC math is pure vanilla JS using native `BigInt`.

---

## 🌐 About Dorkcoin

Dorkcoin is a community-driven memecoin built for the internet's proud misfits — the **Real Dorks**. It runs on its own blockchain using a **Proof-of-Stake (PoS)** consensus algorithm.

- 🌍 Website: [dorkcoin.org](https://dorkcoin.org)
- 🔍 Explorer: [explorer.dorkcoin.org](https://explorer.dorkcoin.org)
- 💾 Wallet: [Dork Core on GitHub](https://github.com/dorkcoinorg/dorkcoin/releases)
- 📄 Whitepaper: [BitcoinTalk](https://bitcointalk.org/index.php?topic=5577864)

---

## 🤝 Contributing

Pull requests are welcome! If you find a bug or have a feature idea, open an issue.

1. Fork the repo
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Commit your changes: `git commit -m 'Add my feature'`
4. Push to the branch: `git push origin feature/my-feature`
5. Open a Pull Request

---

## 📝 License

This project is open-source and available under the [MIT License](LICENSE).

---

<p align="center">Built with ❤️ by Real Dorks · <a href="https://dorkcoin.org">dorkcoin.org</a></p>
