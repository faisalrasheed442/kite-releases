<div align="center">

<img src="images/kite-256.png" width="112" alt="Kite icon: a paper kite on a string">

# Kite — free remote desktop

### See and control another PC, move files between the two, and reach your own PCs from anywhere. Straight from one PC to the other, encrypted end to end. Free, with no account.

![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%7C%2011%20(64--bit)-0078D6?logo=windows&logoColor=white)
![Free](https://img.shields.io/badge/Price-free-16a34a)
![No account](https://img.shields.io/badge/Account-none-a855f7)
![51 languages](https://img.shields.io/badge/Languages-51-7e22ce)

**[User guide](guide/kite-guide.md)** · **[zylio.net/software/kite](https://zylio.net/software/kite)**

</div>

<!-- status -->
> [!NOTE]
> **Kite isn't released yet.** The first version's installer will appear on the
> **[Releases](../../releases)** page and on [zylio.net](https://zylio.net/software/kite). Everything
> below describes that version as it is built today.
<!-- /status -->

---

<p align="center">
  <img src="images/home.png" width="860" alt="Kite's home window, with this PC's Kite ID and one-time code">
</p>

## How it works

1. **On the PC that needs help**, open Kite. It shows a nine-digit **Kite ID** and a **one-time
   code**. Read both to the person helping you, or press **Copy invite** and paste it into a chat.
2. **On the helper's PC**, type the ID, then the code.
3. **A card asks first.** It says who wants to connect and what they may do. Nothing is seen
   until you press **Allow**.
4. **An orange bar** stays at the top of your screen for as long as anyone is connected. One
   press on **End session** stops it.

<p align="center">
  <img src="images/accept.png" width="520" alt="The card that asks before anyone connects, with the four access levels">
</p>

---

## What it does

| | |
|---|---|
| 🖥️ **See and control** | The other PC's screen in a window: mouse, keyboard, any of its monitors, Sharp / Balanced / Smooth picture. |
| 🔐 **You choose what they may do** | **View only**, **Control**, **Control + files** or **Full access**. They can ask for more; you decide. |
| 📁 **Files** | Two panes, this PC and the other one. Drag between them. A transfer that is cut off carries on from where it stopped. |
| 📨 **Send files without a session** | Choose the files and a Kite ID; the other person accepts and picks where they go. |
| 🏠 **Your own PCs** | Set a password and trust the PCs you use, then connect without anyone pressing Allow. |
| 🛡️ **The Kite service** | For Full access: see admin prompts and the Ctrl+Alt+Del screen, restart the PC, and Kite connects again by itself. |
| 🌐 **Works on strict networks** | Direct first. When two PCs can't reach each other, Kite goes through a relay, over TLS on port 443 if nothing else gets through. Still encrypted end to end. |
| 🚨 **Safe from scams** | A warning on every request, no Full access for strangers, a bar that can't be hidden, and **"I think this is a scam"**, which ends the session and blocks that PC. |
| 📒 **Address book** | Names, groups, notes and who is online. A warning if a PC you saved shows a different key. |
| ⌨️ **Ctrl+K** | Finds anything Kite can do. |
| 🌍 **51 languages** | From Arabic to Yoruba. Urdu, Arabic, Persian, Pashto and Punjabi read right to left. |

---

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="images/session.png" alt="A session: the other PC's screen in a window, with the toolbar above it"><br><sub><b>A session.</b> The other PC's screen, with the toolbar above it.</sub></td>
    <td width="50%"><img src="images/files.png" alt="The Files window: this PC on one side, the other PC on the other, transfers below"><br><sub><b>Files.</b> This PC on one side, the other PC on the other.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="images/book.png" alt="The address book"><br><sub><b>Address book.</b> Your PCs and the people you help.</sub></td>
    <td width="50%"><img src="images/settings.png" alt="Settings, in the dark theme"><br><sub><b>Settings.</b> Light, dark and high-contrast themes.</sub></td>
  </tr>
</table>

<p align="center">
  <img src="images/bar.png" width="760" alt="The orange bar on the PC being helped, with End session"><br>
  <sub><b>The bar</b> on the PC being helped: who is connected, what they may do, and End session.</sub>
</p>

---

## Private by design

- **Straight between the two PCs.** The picture, the keys, the files and the chat go directly
  from one PC to the other, encrypted end to end. zylio's server only helps the two PCs find each
  other, and never sees a session.
- **When the relay is needed**, what passes through it is the same encrypted traffic.
- **No account, no telemetry, no analytics.** Kite never sends your screen, your keys, your chat
  or your file names to anyone but the PC you are connected to.

---

## Download & install

| Download | Platform |
|---|---|
| `KiteSetup.exe` | **Windows 10 and 11**, 64-bit |

Kite's installer isn't code-signed yet, so Windows may show **"Windows protected your PC"**. Press
**More info**, then **Run anyway**. The [user guide](guide/kite-guide.md) explains it. Each
release lists the installer's SHA-256 in `SHA256SUMS`, signed with zylio's release key.

Updates are checked against zylio's release key: Kite installs an update only if its signature is
right.

---

## FAQ

**What does it cost?**
Nothing. It is free, for home and for work, and it stays free.

**Does it need an account?**
No. The first time Kite starts, the PC gets a Kite ID. There is nothing to sign up for.

**Can someone connect to my PC without me knowing?**
No. Unless you set up unattended access for your own PCs, every connection waits for you to
press Allow, and the orange bar shows for as long as anyone is connected.

**Somebody phoned me and asked me to install Kite. Is that all right?**
Banks, Microsoft, your mobile company and zylio never call you to ask for this. If someone you
don't know asks for your Kite ID and code, hang up.

**Linux or Mac?**
Windows first. A Linux viewer is planned.

---

## Support Kite

Kite is built by one person, in the evenings. The running costs are a server, a domain, the relay
and a lot of those evenings.

If it helped you, you can chip in:

### ❤️ [patreon.com/zylio](https://www.patreon.com/zylio)

**Nothing is locked behind it.** Every feature stays available to everyone, whether or not anybody
ever contributes. There will never be a supporters-only build.

---

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/by-zylio-on-dark-64h.png">
  <img src="images/by-zylio-light-64h.png" height="32" alt="by zylio">
</picture>

Built by **[zylio](https://zylio.net)**, an independent software studio.

**Product page:** [zylio.net/software/kite](https://zylio.net/software/kite)

© 2026 zylio. All rights reserved.

</div>
