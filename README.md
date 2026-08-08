# top.gg-automation-voter-Server-Bot-
An automated script file that allows you to automatically cast unlimited votes for your Discord bot or Discord server on top.gg.

To access the file, you can obtain it for free by registering at ..... and acquiring the necessary credits. If you need assistance, you can get help by sending a request to the Discord account ``badmoonrison_`` (ID: ``273654691760701441``). RisonShop™ wishes you happy usage.

<div align="center">

<h1>🗳️ Vote Bumper</h1>
<p><strong>Automated Top.gg Discord Server Vote Bumper with NopeCHA Captcha Solving</strong></p>

<p>
  <img src="https://img.shields.io/badge/version-1.0.0-blue?style=for-the-badge" alt="Version"/>
  <img src="https://img.shields.io/badge/node.js-%3E%3D18.x-green?style=for-the-badge&logo=node.js" alt="Node.js"/>
  <img src="https://img.shields.io/badge/license-Proprietary-red?style=for-the-badge" alt="License"/>
  <img src="https://img.shields.io/badge/owner-risonshop%E2%84%A2-purple?style=for-the-badge" alt="Owner"/>
</p>

<p>
  <strong>© 2024–2026 RisonShop™ — All Rights Reserved.</strong>
</p>

</div>

---

## ⚠️ Legal Notice

> **This software is the exclusive intellectual property of risonshop™.**
> Unauthorized copying, modification, redistribution, or resale of this software or any of its components — in whole or in part — is **strictly prohibited** and will result in immediate legal action.
> See the [License](#-license) section for full legal terms.

---

## 📖 Overview

**Vote Bumper** is a powerful automated tool developed by **risonshop™** that:

- Automatically votes for your Discord server on [Top.gg](https://top.gg) using multiple Discord tokens
- Solves hCaptchas automatically via the **NopeCHA** API
- Manages multiple tokens in a sequential queue with a **mutex lock** (only one browser instance active at a time)
- Automatically re-votes every **12 hours and 5 minutes** after a successful vote
- Retries after **5 minutes** on failure
- Supports the **Brave Browser** with Selenium WebDriver

---

## ✨ Features

| Feature | Description |
|---|---|
| 🔄 Multi-token Support | Rotate through multiple Discord tokens automatically |
| 🔒 Mutex Lock | Guarantees only one browser session runs at a time |
| 🤖 Auto Captcha Solving | Uses NopeCHA API to solve hCaptcha challenges |
| ⏰ Smart Scheduling | 12h 5m interval after success, 5m retry on failure |
| 📊 Detailed Logging | Color-coded, timestamped logs for every action |
| 💾 Persistent State | Token vote history is saved and survives restarts |

---

## ⚙️ Configuration

Edit `config.json` before running:

```json
{
  "braveBinaryPath": "C:\\Program Files\\BraveSoftware\\Brave-Browser\\Application\\brave.exe",
  "captchaExtensionPath": "extensions",
  "nopechaApiKey": "YOUR_NOPECHA_API_KEY",
  "voteUrl": "https://top.gg/discord/servers/YOUR_SERVER_ID/vote",
  "voteIntervalMs": 43500000,
  "captchaSolveMaxAttempts": 50,
  "captchaSolvePollMs": 6000,
  "headless": false,
  "tokens": [
    "DISCORD_TOKEN_1",
    "DISCORD_TOKEN_2"
  ]
}
```

| Key | Description |
|---|---|
| `braveBinaryPath` | Full path to your Brave Browser executable |
| `captchaExtensionPath` | Path to the NopeCHA browser extension folder |
| `nopechaApiKey` | Your NopeCHA API key from [nopecha.com](https://nopecha.com) |
| `voteUrl` | The Top.gg vote URL of your Discord server |
| `voteIntervalMs` | Vote interval in milliseconds (default: 43,500,000 ms = 12h 5m) |
| `captchaSolveMaxAttempts` | Maximum number of captcha solve attempts per session |
| `captchaSolvePollMs` | Polling interval (ms) while waiting for captcha solution |
| `headless` | Run browser in headless mode (true/false) |
| `tokens` | Array of Discord user tokens to use for voting |

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) v18 or higher
- [Brave Browser](https://brave.com/) installed
- A valid [NopeCHA](https://nopecha.com/) API key
- One or more Discord user tokens

### Installation (from source)

```bash
# 1. Clone the repository
git clone https://github.com/risonshop/vote-bumper.git
cd vote-bumper

# 2. Install dependencies
npm install

# 3. Configure the tool
# Edit config.json with your tokens, NopeCHA key, and vote URL

# 4. Start the bot
npm start
```

### Running the Executable (.exe)

If you have the pre-built executable:

1. Place `vote_bumper.exe` in a folder alongside your `config.json` and `extensions/` folder
2. Double-click `vote_bumper.exe` — or run it from the terminal:

```cmd
vote_bumper.exe
```

> **Note:** The `config.json` file must be in the **same directory** as the executable.

---

## 📁 Project Structure

```
vote_bumper/
├── index.js                  # Main entry point
├── config.json               # Configuration file
├── package.json
├── start.bat                 # Windows launcher script
├── extensions/               # NopeCHA browser extension
├── data/                     # Persistent token state storage
├── scripts/
│   └── install_chromedriver.js
└── untils/
    ├── browserOptions.js     # Selenium / Brave browser setup
    ├── discordAuth.js        # Discord login automation
    ├── logger.js             # Color-coded console logger
    ├── nopechaHelper.js      # NopeCHA captcha solver helper
    ├── tokenStore.js         # Token state & scheduling store
    └── voteFlow.js           # Core voting automation flow
```

---

## 📜 License

```
RISONSHOP™ PROPRIETARY SOFTWARE LICENSE
Version 1.0 — Effective Date: 2024

Copyright © 2024–2026 risonshop™. All Rights Reserved.

GRANT OF USE
This software ("Vote Bumper") is provided exclusively by risonshop™
for private, non-commercial use by the original, authorized licensee only.
No license, right, or permission is granted beyond what is expressly
stated in this document.

RESTRICTIONS — THE FOLLOWING ARE STRICTLY PROHIBITED:

  1. MODIFICATION: You may not alter, adapt, translate, decompile,
     disassemble, reverse-engineer, or create derivative works based
     on this software or any portion thereof.

  2. REDISTRIBUTION: You may not copy, share, publish, upload, or
     otherwise distribute this software to any third party, whether
     for free or for a fee, in original or modified form.

  3. RESALE & COMMERCIAL USE: You may not sell, sublicense, rent,
     lease, or otherwise transfer this software or any rights in it
     for commercial gain without prior written consent from risonshop™.

  4. REMOVAL OF NOTICES: You may not remove, obscure, or alter any
     copyright, trademark, or proprietary notices embedded in the
     software.

LEGAL ACTION
Any violation of the terms above constitutes an infringement of
risonshop™'s intellectual property rights and will result in:

  * Immediate civil litigation for copyright infringement and damages
    pursuant to applicable national and international copyright laws,
    including but not limited to the DMCA (17 U.S.C. § 501 et seq.)
    and the EU Directive 2001/29/EC.

  * Claims for statutory and actual damages, including lost profits,
    disgorgement of profits made by the infringer, and all legal
    costs and attorney's fees incurred by risonshop™.

  * Injunctive relief to immediately cease all infringing activities.

  * Criminal referral where applicable under national law for willful
    copyright infringement.

risonshop™ actively monitors the distribution of this software.
Any unauthorized copies, forks, or derivative products will be
subject to takedown notices and legal proceedings without further
warning.

DISCLAIMER OF WARRANTIES
This software is provided "as is" without warranties of any kind,
express or implied. risonshop™ shall not be liable for any damages
arising from the use or inability to use this software.

CONTACT
For licensing inquiries or authorized use requests, contact:
  risonshop™ Legal Department
  © risonshop™ — All Rights Reserved.
```

---

<div align="center">
  <p>Made with ❤️ by <strong>risonshop™</strong></p>
  <p><sub>© 2024–2026 risonshop™ — Unauthorized use is strictly prohibited.</sub></p>
</div>
