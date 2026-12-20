---
title: Kite user guide
description: How to use Kite, the free remote-desktop app for Windows from zylio. Let someone see and control your PC, help someone on theirs, move files between two PCs, and reach your own PCs with a password.
---

This guide is for Kite 0.1.7. Every section says what Kite does today. Where something has not been tried yet, the section says so.

The people, PCs and Kite IDs in the pictures are made up. Some pictures were made with an earlier
build, so a line of text in them can differ from what you see.

## Contents

**Part 1. Get started**

- [1. What you need](#1-what-you-need)
- [2. Run once or install](#2-run-once-or-install)
- [3. Your Kite ID and code](#3-your-kite-id-and-code)
- [4. A tour of the window](#4-a-tour-of-the-window)

**Part 2. Get help**

- [5. Let someone in](#5-let-someone-in)
- [6. The access levels](#6-the-access-levels)
- [7. The session bar](#7-the-session-bar)
- [8. Ending a session](#8-ending-a-session)
- [9. Staying safe](#9-staying-safe)

**Part 3. Help someone**

- [10. Connect](#10-connect)
- [11. The toolbar](#11-the-toolbar)
- [12. Keys and monitors](#12-keys-and-monitors)
- [13. Quality](#13-quality)
- [14. Chat](#14-chat)

**Part 4. Files**

- [15. Copy files in a session](#15-copy-files-in-a-session)
- [16. Send files without the screen](#16-send-files-without-the-screen)
- [17. Resume](#17-resume)
- [18. Conflicts](#18-conflicts)

**Part 5. Your own PCs**

- [19. Unattended access](#19-unattended-access)
- [20. Trusted devices](#20-trusted-devices)
- [21. The Kite service, and restarting the other PC](#21-the-kite-service-and-restarting-the-other-pc)
- [22. The address book](#22-the-address-book)

**Part 6. Settings**

- [23. Settings: General](#23-settings-general)
- [24. Settings: Security](#24-settings-security)
- [25. Settings: Unattended](#25-settings-unattended)
- [26. Settings: Display and quality](#26-settings-display-and-quality)
- [27. Settings: Files](#27-settings-files)
- [28. Settings: Network](#28-settings-network)
- [29. Settings: Languages and look](#29-settings-languages-and-look)
- [30. Settings: Updates](#30-settings-updates)
- [31. Settings: About](#31-settings-about)

**Part 7. Help**

- [32. Network and relay](#32-network-and-relay)
- [33. If something goes wrong](#33-if-something-goes-wrong)
- [34. Keyboard shortcuts and the command palette](#34-keyboard-shortcuts-and-the-command-palette)
- [35. Updates](#35-updates)
- [36. Uninstalling](#36-uninstalling)
- [37. Words you will see](#37-words-you-will-see)
- [38. Get help](#38-get-help)

# Part 1. Get started

## 1. What you need

- Two PCs with 64-bit Windows, and Kite running on both. Kite is made for Windows 10 and 11. So far
  it has only been tried on Windows 11.
- An internet connection on both PCs. A small zylio server introduces the two PCs to each other.
  After that the picture, the keys and the files go straight from one PC to the other, encrypted
  end to end. When a direct line between the two PCs is blocked, they go through a relay instead,
  still encrypted end to end. See [32. Network and relay](#32-network-and-relay).
- On the PC whose screen is shown: a graphics chip that can make H.264 video. So far only NVIDIA
  graphics have been tried.
- A way to talk to the other person, such as a phone call, so one of you can read out a Kite ID and
  a code.

You don't need an account. Kite is free.

So far Kite has been tried with both ends on one PC. Two PCs on two different networks have not
been tried yet.

## 2. Run once or install

Kite comes as one file, `KiteSetup.exe`. This version has not been released, so there is nowhere
to download that file yet.

Windows may show **Windows protected your PC** when you open it, because Kite isn't signed with a
publisher certificate. Press **More info**, check that the file is `KiteSetup.exe` from zylio.net,
then press **Run anyway**.

When you open `KiteSetup.exe`, Setup may first ask whether to install for you only or for all
users of this PC. For you only needs no administrator. For all users needs an administrator, and
only then can the Kite service be installed (see
[21. The Kite service, and restarting the other PC](#21-the-kite-service-and-restarting-the-other-pc)).

Then Setup asks **How would you like to use Kite?**

- **Run Kite once (nothing is installed)**: Kite opens straight away from a temporary folder.
  When you close the Kite window, Kite quits and that folder is removed. Use this for a quick
  session, for example when someone is helping you.
- **Install Kite**: Kite is put on this PC. Use this on a PC where you use Kite often.

When you install, Setup offers these options:

- **Start Kite when Windows starts, so your own PCs can reach this one**. This is ticked to begin
  with. Kite then starts when you sign in to Windows and waits by the clock without opening its
  window. You can change this later in [23. Settings: General](#23-settings-general).
- **Put a Kite icon on the desktop**. This is not ticked to begin with.
- **Install the Kite service**. Only shown when you install for all users. It is not ticked to
  begin with.

After installing, leave **Open Kite** ticked on the last page, or open Kite from the Start menu.

Either way, Kite keeps its settings and this PC's key in the Kite folder in your AppData
(`%APPDATA%\Kite`). That is why this PC has the same Kite ID the next time, also after
**Run Kite once**.

## 3. Your Kite ID and code

Open Kite. The **Connect** page shows the two things another person needs to reach this PC.

![The Connect page with the Kite ID 482 913 076 and the one-time code 7Q4-K2M](images/connect.png)

- **Your Kite ID** is 9 digits in three groups, like `482 913 076`. This PC keeps the same ID every
  time Kite starts.
- The **One-time code** is 6 characters, like `7Q4-K2M`. It never contains 0, 1, I, L or O, so it
  is easy to read out over the phone.

To give them to someone:

1. Read both to the person helping you. Or press **Copy invite** and paste the message into a chat
   or an email. It looks like this: `Kite ID 482 913 076, code 7Q4-K2M`.
2. Wait for the card that asks whether they may connect. See [5. Let someone in](#5-let-someone-in).

**Copy** copies only the ID.

The code changes by itself. Beside it, Kite says: “A new one after every session, and every 30
minutes.”

- After every session, Kite makes a new code. The next person needs the new one.
- A code that has been on the screen for 30 minutes is replaced.
- **New code** makes a new one now. The old one no longer works.
- Five wrong tries throw the code away and make a new one.

The line at the top right of the card says how things stand:

| Line | What it means |
|---|---|
| Getting your Kite ID | Kite is still asking the zylio server for this PC's ID. |
| Ready. Nobody is connected. | Others can ask to connect. |
| Connections are off | You chose **Off** under **Allow connections**. |
| Not reachable from the internet right now | Kite can't reach the zylio server. |
| Amina's laptop is connected | Someone is connected to this PC now. |

> Tip: The icon by the clock has **Copy my Kite ID** in its right-click menu.

## 4. A tour of the window

![The Kite window on the Connect page](images/connect.png)

**On the left** are Kite's pages: **Connect**, **Address book**, **Files** and **Sessions**. At
the bottom are a line about your network and **Settings**. When the window is narrower than about
1000 pixels, the left side shows icons only.

**At the top** is the field where you type or paste a Kite ID, the **Connect** key, and a round
key that switches the theme between light, dark and high contrast. When a newer Kite is ready, an
**Update ready** key shows there too. See [35. Updates](#35-updates).

**Connect** is the home page:

- **Your Kite ID** and the **One-time code**. See [3. Your Kite ID and code](#3-your-kite-id-and-code).
- **Allow connections**: who may ask to connect to this PC.
  - **Ask me every time**: you press Allow for each connection.
  - **Only my address book**: everyone else is turned away.
  - **Off**: nobody can ask to connect.
- A line that says whether unattended access is on, with **Set up** beside it. See
  [19. Unattended access](#19-unattended-access).
- **Recent**: the last five PCs you were connected with, in either direction. **Connect** connects
  to that PC again. **Save** puts it in your address book.

**Address book** holds the PCs you chose to keep. See [22. The address book](#22-the-address-book).

**Files** is where you send files without sharing a screen, and where every transfer that is
moving is listed. See [16. Send files without the screen](#16-send-files-without-the-screen).

**Sessions** is the log of every connection in or out.

![The Sessions page with four sessions](images/sessions.png)

Each line says who, which way (an arrow up means you connected to them, an arrow down means they
connected to this PC), when, for how long, whether it was direct or through the relay, how it
ended and at which access level.

- **Details** opens what happened on the way: a change of level, a pause, a dropped connection,
  how many files moved and how big they were. File names and anything typed or shown are not
  written down. Chat is written down only if you switched on **Keep chat in the session log** in
  [24. Settings: Security](#24-settings-security).
- A warning triangle means the other side tried to use the mouse or keyboard when the level didn't
  allow it. Kite refused it.
- Five wrong codes and wrong unattended passwords are written here too.
- **Connect**, on a session you started, connects to that PC again.
- **Export as text** saves the list as a text file.

The log is kept on this PC for 90 days unless you change that in
[24. Settings: Security](#24-settings-security). It is never sent anywhere.

**Closing the window** does not quit Kite. Kite stays by the clock so this PC can still be
reached, and Windows tells you so the first time. Click the Kite icon by the clock to open the
window again. Right-click it for **Open Kite**, **Copy my Kite ID** and **Quit Kite**. Quitting
Kite ends every session.

Closing the window does quit Kite in two cases: when you started it with **Run Kite once**, and
when you switched off **Close to the tray** in [23. Settings: General](#23-settings-general) and
no session is running.

> Tip: Press Ctrl+K for the command palette: type a few letters of what you want to do. See
> [34. Keyboard shortcuts and the command palette](#34-keyboard-shortcuts-and-the-command-palette).

# Part 2. Get help

## 5. Let someone in

1. Open Kite. Read **Your Kite ID** and the **One-time code** to the person helping you, or send
   them with **Copy invite**.
2. They type them into Kite on their PC. A card appears in the middle of your screen.

   ![The accept card: Amina's laptop wants to connect](images/accept.png)

3. Look at who is asking: the name, the Kite ID, and whether it says **In your address book** or
   **Not in your address book**. When the card says “… is the name they gave”, that name is only
   what the other person typed into their own Kite.
4. Choose what they may do. Click one of the four levels or press 1, 2, 3 or 4. See
   [6. The access levels](#6-the-access-levels).
5. Press **Allow** (or Enter) to let them in. Press **Decline** (or Esc) to say no.

They see nothing and can touch nothing until you press Allow. The card declines by itself after
30 seconds, and closing it is also a no.

Every card carries the warning “Never let a stranger connect. Banks, Microsoft, your mobile
company and zylio never call you to ask for this.”

The card only appears after the right code was given. A wrong code never reaches you. After five
wrong codes Kite throws the code away, makes a new one, tells you in a Windows notification and
writes it on the **Sessions** page.

When you allow, an orange bar appears at the top of your screen and Windows shows a notification
that says who is connected and at which level. See [7. The session bar](#7-the-session-bar).

The level that is already selected on the card is the one that PC had last time, if it is in your
address book. Otherwise it is the level they asked for. It is never Full access for a PC that is
not in your address book.

**Someone you don't know**

![The accept card for a PC that is not in the address book, with the warning in red](images/accept-stranger.png)

When the PC is not in your address book, the warning is red and **Full access** is greyed out.
Tick **I know this person. Let me offer Full access.** only if you are sure who it is.

**A different key**

![The accept card with a warning that the PC shows a different key](images/accept-key.png)

Kite remembers the key of each PC in your address book. If a PC answers for that Kite ID with
another key, the card says so in red. It may not be the PC you know. If Kite was not reinstalled
there and you are not sure, press **Decline** and ask them.

> Tip: The other person can't press Allow for you. Mouse and keyboard from the other PC never
> reach Kite's own windows. While someone controls this PC, Kite's window is minimised so it isn't
> in their way, and it comes back when the session ends.

## 6. The access levels

You choose the level on the accept card, and you can change it at any time from the orange bar.

| Level | What the other person can do |
|---|---|
| **View only** | Sees your screen. Can't touch anything. |
| **Control** | Uses your mouse and keyboard while you watch. Text that either of you copies is shared between the two PCs. |
| **Control + files** | Also copies files between the two PCs. They can look through the folders on your PC, copy both ways, make folders, rename and delete. What they delete goes to your Recycle Bin. |
| **Full access** | Everything in Control + files. On a PC with the Kite service, also admin prompts, Ctrl+Alt+Del and restarting the PC. Without the service, the same as Control + files. |

The accept card says which of these two is true for your PC. Without the service it says: “Admin
prompts can't be seen or answered without the Kite service (Settings, Unattended).” When Windows
shows an admin prompt or the lock screen on your PC and you don't have the service, the other
person gets a message that says so, and you have to answer it yourself. See
[21. The Kite service, and restarting the other PC](#21-the-kite-service-and-restarting-the-other-pc).

The level is checked on your PC. If the other side tries more than the level allows, your PC
refuses it and marks the session on the **Sessions** page.

**To change the level during a session**

1. Press **Change level** on the orange bar.
2. Choose the level.

A lower level takes effect at once. Keys and mouse buttons the other person was holding down are
let go. Going below Control + files stops every file transfer.

**When they ask for more**

![The orange bar with the question: Amina's laptop asks for Control + files](images/bar-ask.png)

The other person can ask for a higher level. Nothing changes until you press **Allow**.
**Keep as it is** leaves the level where it was.

## 7. The session bar

![The orange session bar: Amina's laptop is connected, Control, 12:04](images/bar.png)

While someone is connected to this PC, an orange bar sits at the top of your main screen. It
stays on top of other windows and can't be closed. It says who is connected, at which level and
for how long.

| Key | What it does |
|---|---|
| **Change level** | Gives the other person more or less. See [6. The access levels](#6-the-access-levels). |
| **Pause input** | Stops their mouse and keyboard at once. They can still watch. **Resume input** gives it back. This key is not shown at View only. |
| **Chat** | Opens the chat under the bar. See [14. Chat](#14-chat). |
| **Scam?** | Asks whether something feels wrong. See [9. Staying safe](#9-staying-safe). |
| **End session** | Ends the session now. |

The words on the bar change with what is happening:

- “Amina's laptop is connected”
- “Paused. Amina's laptop can watch, not touch”
- “Copying 3 files to Amina's laptop (40%)”, or “from” when the files come to your PC
- “Connection lost. Waiting for Amina's laptop to reconnect”
- “Amina's laptop is sending you files”, when they only send files and can't see your screen

The bar belongs to Kite. If Kite is quit on this PC, every session ends with it.

On a PC with the Kite service, the service also shows an orange bar of its own while someone is
connected. A click on that bar ends every session.

## 8. Ending a session

Either side can end a session at any time.

- On the PC that is being helped: press **End session** on the orange bar.
- On the PC that is helping: press **End** on the toolbar, press Ctrl+W, or close the session
  window.

Quitting Kite on either PC also ends it. Closing the main Kite window does not: Kite stays by the
clock while a session runs.

When a session ends, Windows shows a notification on both PCs and the session is written on the
**Sessions** page. Kite makes a new one-time code after every session, so the code that was used
no longer works.

If the connection drops, Kite tries to bring it back by itself for up to a minute. Nobody has to
press Allow again. If it can't, the session ends and the notification says the connection was
lost.

## 9. Staying safe

**Never let a stranger connect.** Banks, Microsoft, your mobile company and zylio never call you
to ask for this.

- **If something feels wrong**, press **Scam?** on the orange bar, then
  **I think this is a scam**. That ends the session at once and blocks that Kite ID on this PC, so
  it can't ask again. If you had trusted that PC for unattended access, it is no longer trusted.
  **It's fine** closes the question and changes nothing. If someone asked you for a bank code, a
  password or money, it is a scam.
- **Telling zylio.** After **I think this is a scam**, Kite asks whether to tell zylio. Only if you
  press **Tell zylio** does Kite send that PC's Kite ID and the time of the session, nothing about
  you or what happened. **Not now** sends nothing. When three different PCs have reported the same
  Kite ID within 30 days, zylio's server blocks that ID for everyone until zylio has looked at it.
- **Blocked PCs.** The IDs you blocked are listed under **Settings**, **Security**,
  **Blocked PCs**. **Unblock** lets one ask to connect again.
- **Give the lowest level that does the job.** View only is enough to show someone a problem.
- **Pause input** stops the other person's mouse and keyboard while you do something yourself.
  They still see your screen.
- **Choose who may ask.** Under **Allow connections** on the Connect page, **Only my address book**
  turns away every PC you have not saved, and **Off** turns away everyone, unattended access
  included.
- **Look at the Sessions page** now and then. Every connection in or out is written there.
- **You are always told.** Windows shows a notification every time someone connects to this PC
  and every time a session ends. The orange bar is on screen for as long as someone is connected.

What Kite does by itself:

- The one-time code is checked on both PCs and is never sent anywhere.
- The picture, the keys and the files go between the two PCs encrypted end to end, directly or
  through the relay. The zylio server only introduces the two PCs. It never gets your screen, your
  keys, your chat or your file names.
- Links in chat can't be clicked.
- There is no account. Kite sends nothing to zylio about what you do. The only exception is a scam
  report, and only when you press **Tell zylio**.

# Part 3. Help someone

## 10. Connect

1. Ask the other person for their Kite ID and one-time code, or for the invite message.
2. Type or paste it into the field at the top of the Kite window. Ctrl+N puts the cursor there.
   You can paste the whole invite message.
3. Press **Connect** or Enter. A small window shows the steps.

   ![The connecting window with its four steps](images/connecting.png)

4. If you gave only the ID, Kite asks for the code. Type it and press **Continue**.

   ![The connecting window asking for the one-time code](images/code.png)

5. Wait while the other person chooses. They have 30 seconds to press Allow. Then the session
   window opens with their screen in it.

The steps are **Finding the PC**, **Checking the one-time code**, **Asking … to allow** and
**Connecting directly**. **Cancel** stops at any step. If a direct line can't be made, Kite goes
through the relay by itself. See [32. Network and relay](#32-network-and-relay).

You can also press **Connect** beside a PC under **Recent**, in the **Address book** or on the
**Sessions** page. You still need that PC's current code, or its unattended password if it trusts
the PC you are on.

Kite asks for Control, or for the level that PC had last time if it is in your address book. The
other person decides what you get.

If it doesn't work, the window says why and what to do.

![The connecting window saying that Amina's laptop isn't online](images/failed-offline.png)

Every message is listed in [33. If something goes wrong](#33-if-something-goes-wrong).

Kite can't find PCs on your own network without an ID. You always connect with a Kite ID.

## 11. The toolbar

The session window shows the other PC's screen with one toolbar above it.

![The session window's toolbar. This picture was made without a second PC, so the area for the other screen is empty](images/session.png)

From left to right:

- The **name** of the other PC and your **level**.
- **Ask for more**: asks the other person for a higher level. Nothing changes until they allow
  it. This key is not shown at Full access.
- A **padlock**. Point at it to read how you are connected. Green: “Encrypted end to end.
  Connected directly.” Amber: “Encrypted end to end. Going through the relay, because a direct
  line wasn't possible.”
- The **time** the session has run, then the size of the picture, frames a second and how much is
  being sent, like `2560 × 1440 · 60 fps · 4.2 Mbit/s`.
- **Screen 1**: chooses which of the other PC's screens you see. It is only there when that PC has
  more than one. See [12. Keys and monitors](#12-keys-and-monitors).
- **Keys**: sends key combinations. See [12. Keys and monitors](#12-keys-and-monitors).
- **Sharp**, **Balanced**, **Smooth**. See [13. Quality](#13-quality).
- **Files**: opens the files window. It needs Control + files or Full access. See
  [15. Copy files in a session](#15-copy-files-in-a-session).
- The **clipboard** key: while it is on and you have control, text that either of you copies is
  shared between the two PCs, up to 1 MB. With Control + files or Full access, files and folders
  copied in Explorer can be pasted on the other PC too: copy them on one PC, then paste in a
  folder on the other. They cross only when pasted, and Windows shows its usual copy progress.
  Up to 10,000 files and folders at once; for more, use **Files**. Pictures are not shared.
  Click the key to stop sharing.
- **Chat**. See [14. Chat](#14-chat).
- **Full screen** (F11): the toolbar hides after a moment. Move the pointer to the top edge of the
  screen to bring it back, and press the key again to leave full screen.
- **End** (Ctrl+W): ends the session.

F11 and Ctrl+W work while the toolbar or the chat has the keyboard. While the picture has it,
every key goes to the other PC. Click the toolbar first.

The picture always keeps the shape of the other screen. It is made as large as fits in the window
and is never stretched.

A line under the toolbar tells you when something is in the way:

![The session window at View only, with the line that says so](images/session-view.png)

| Line | What it means |
|---|---|
| View only. You see the screen and can't touch anything. | Ask for more if you need to use the mouse and keyboard. |
| … paused your mouse and keyboard. You can still watch. | The other person pressed **Pause input**. |
| The connection dropped. Reconnecting by itself for up to a minute. Nobody has to press Allow again. | Wait. Your level and the screen you were looking at are kept. |
| … is showing an admin prompt or its lock screen. Kite can't show or press it from here: ask someone there to answer it. | Someone at that PC has to answer it. The picture comes back afterwards. |
| … is restarting. Kite connects again by itself when it is back. | You chose **Restart and reconnect**. See [21](#21-the-kite-service-and-restarting-the-other-pc). |

**A different key.** If a PC in your address book answers with a different key than the one Kite
remembers, a red line says so at the top of the session window, also in full screen. It may not be
the PC you know. **End the session** ends it. **The new key is right** keeps the new key from now
on: press it only after you have asked the owner and compared the key with them.

## 12. Keys and monitors

**Keys**

Click on the picture. What you type now goes to the other PC. The other PC's own keyboard layout
decides which letter each key gives.

While the picture has the keyboard, the Windows key, Alt+Tab, Ctrl+Esc and Alt+Esc also go to the
other PC and not to yours.

To send one of these without pressing it:

1. Press **Keys** on the toolbar.
2. Choose **Win**, **Alt + Tab**, **Ctrl + Esc** or **Print Screen**.

**Keys** is greyed out at View only, while the other person has paused your input, and while the
connection is being made again.

Ctrl+Alt+Del can't be typed from afar. When the other PC has the Kite service and you have Full
access, the **Keys** menu also has **Ctrl + Alt + Del** and **Restart and reconnect…**. See
[21. The Kite service, and restarting the other PC](#21-the-kite-service-and-restarting-the-other-pc).
Without the service, ask someone at the other PC to press it.

**Monitors**

When the other PC has more than one screen:

1. Press **Screen 1** on the toolbar.
2. Choose a screen from the list. Each line gives its size, and the main screen is marked “main”.
   Or choose **All screens, side by side** to see them all in one picture.

## 13. Quality

Three keys on the toolbar set how the other screen is sent.

| Mode | Use it for | What Kite sends |
|---|---|---|
| **Sharp** | Reading text | The screen at its own size, up to 3840 × 2160, with up to 16 Mbit/s |
| **Balanced** | Most work | The screen scaled down to fit in 1920 × 1080 if it is bigger, with up to 8 Mbit/s |
| **Smooth** | Video and things that move | The screen scaled down to fit in 1280 × 720, with up to 4 Mbit/s |

Kite measures what the line between the two PCs carries and sends less when it has to. When
nothing changes on the other screen, almost nothing is sent.

The numbers beside the padlock on the toolbar show the picture's size, frames a second and how
much is being sent right now.

To choose the mode every session starts with, and the most frames a second this PC sends, see
[26. Settings: Display and quality](#26-settings-display-and-quality).

## 14. Chat

On the PC that is helping, press the **Chat** key on the toolbar. The chat opens on the right of
the session window.

![The session window with the chat open on the right](images/session-chat.png)

On the PC that is being helped, press **Chat** on the orange bar. The chat opens under the bar.

![The orange bar with the chat open under it](images/bar-chat.png)

1. Type in **Write a message**.
2. Press Enter or the arrow key beside the field.

When the other person writes and your chat is closed, it opens by itself.

Chat is plain text. Links can't be clicked. You can select a message with the mouse to copy it.

Chat is gone when the session ends, unless you switched on **Keep chat in the session log** in
[24. Settings: Security](#24-settings-security). Then what both of you typed is kept in that
session's **Details** on the **Sessions** page, on this PC only.

# Part 4. Files

## 15. Copy files in a session

You need the level Control + files or Full access. If you have less, press **Ask for more** on the
toolbar.

1. Press **Files** on the toolbar. A window opens with **This PC** on the left, the other PC on
   the right, and **Transfers** below.

   ![The files window with two panes and two transfers](images/files-window.png)

2. On each side, open the folder you want. Double-click a folder to go in. The first key above the
   list goes up one folder and the second shows the drives and the usual places (Desktop,
   Documents, Downloads). You can also type a path into the field and press Enter.
3. Select the files or folders to copy.
4. Drag them to the other side. Or press the arrow key between the two sides. Or right-click and
   choose **Copy to the other PC** or **Copy to this PC**.

The files go into the folder that the other side is showing. Open a folder there first.

**Transfers** shows each copy with how much has arrived, the speed and the time left.

- **Pause** and **Resume** are there for copies going to the other PC.
- The **X** stops a copy and removes the file that was not finished.
- **Clear finished** takes finished copies off the list.

The same list is on the **Files** page of the main window. When a copy is done, Windows shows a
notification.

Other things you can do in this window:

- Drag files from Windows Explorer onto the other PC's side to send them. Dragging from this
  window out to Windows Explorer doesn't work in this version.
- Right-click for **New folder**, **Rename** and **Delete**. Kite asks before it deletes, and what
  you delete goes to the Recycle Bin of the PC it was on.
- Double-click a file on **This PC** to open it.
- The key at the right of the path field looks at the folder again.

What Kite does by itself:

- Every piece of a file is checked when it arrives. The file gets its real name only when all of
  it is there. Until then it is called `name.kitepart`.
- Folders arrive with everything inside them, and files keep the date they were last changed.
- The person at the other PC sees on the orange bar that files are moving, and which way.
- The other PC can't look at your folders. Only the PC that is helping can start a copy.
- On a PC with the Kite service, files are read and written as the person signed in there, in
  their own folders and with their rights. While nobody is signed in there, files are refused.

If the other person lowers your level, every copy stops and the window says “The other PC allows
this only at “Control + files” or “Full access”. Ask them to change the level.”

## 16. Send files without the screen

Use this to hand files to another PC. You don't see their screen and they don't see yours.

![The Files page with the Send files key](images/files-page.png)

1. Open the **Files** page and press **Send files**, or press Ctrl+Shift+F in the main window.
2. Press **Add files** or **Add a folder** and choose what to send. **Clear** empties the list.
3. Under **To**, type the other PC's Kite ID or paste their invite.
4. Press **Send**. The key shows how many things are in the list, like **Send 3**.
5. If you gave only the ID, type the other PC's one-time code when Kite asks for it.
6. Wait for the other person to accept.

The **Files** page shows the files moving. When everything has arrived, the connection ends by
itself and Windows shows a notification.

**On the PC that receives**

![The accept card: Amina's laptop wants to send you 3 files](images/accept-files.png)

A card says who wants to send, how many files and how big. Under it is the folder where the files
will be saved.

1. Press **Change** if you want another folder.
2. Press **Accept the files**, or **Decline**.

If **Ask where to save every time** is on in [27. Settings: Files](#27-settings-files), Kite asks
for the folder when you press **Accept the files**, unless you already chose one with **Change**.

The card declines by itself after 30 seconds. While files arrive, the orange bar says “… is
sending you files”. It has **Chat**, **Scam?** and **End session**. When the files are there,
Windows shows a notification with the folder.

The files are saved in the Kite folder inside Downloads unless you chose another folder in
[27. Settings: Files](#27-settings-files).

## 17. Resume

A copy that was broken off can carry on where it stopped.

**When the connection drops during a session:** the copy says “Waiting for the connection. It
carries on by itself.” Kite reconnects for up to a minute. When the connection is back, only the
pieces that are still missing are sent.

**When the session ended, or Kite or the PC was restarted:**

1. Connect again.
2. Copy the same files from the same PC into the same folder.

Kite finds the unfinished `name.kitepart` file and fetches only what is missing. This works when
the file still has the same size and the same date as before. If it changed, the copy starts from
the beginning. Files smaller than 1 MB always start from the beginning.

Stopping a copy with the **X** removes the unfinished file, so there is nothing to carry on from.

Unfinished copies are kept for 7 days unless you change that under **Keep unfinished transfers
for** in [27. Settings: Files](#27-settings-files). When Kite starts, it removes older ones,
together with their `name.kitepart` files.

## 18. Conflicts

When a file with the same name is already in the folder, Kite stops and asks.

| Key | What happens |
|---|---|
| **Replace** | The new file takes the place of the one that is there. |
| **Keep both** | The new file is saved beside it with (2) in its name. |
| **Skip** | This file is left out. |

Tick **Do this for the other … too** to give the same answer for every other file that is already
there. Closing the question skips that one file.

Who is asked:

- In a session, the person who is helping, for copies in both directions.
- With **Send files**, the person who receives.

# Part 5. Your own PCs

## 19. Unattended access

Unattended access lets PCs you trust connect to this PC with a password, when nobody is here to
press Allow.

**It works while you are signed in to Windows and Kite is running.** So leave the PC signed in,
and leave Kite running by the clock. Reaching a PC before anyone has signed in, or after signing
out, needs the Kite service, and has not been tried yet. See
[21. The Kite service, and restarting the other PC](#21-the-kite-service-and-restarting-the-other-pc).

**To set it up on the PC you want to reach**

1. On the **Connect** page, press **Set up** beside “Unattended access is off”. Or open
   **Settings**, **Unattended** and press **Set up**.

   ![The Unattended access window with a password set and one trusted PC](images/unattended.png)

2. Type a password of at least 10 characters into **New password** and press **Set password**. A
   longer password is stronger. The line under the field says **Fair**, **Good** or **Strong**.
3. Add at least one trusted PC. See [20. Trusted devices](#20-trusted-devices).
4. Turn on the switch at the top right. It can't be turned on before a password is set.

Once a password is set, every change in this window needs it. Type it into **Current password**
first. If it is wrong, the window says “That isn't the current password. Nothing was changed.”
**Change password** sets a new one.

Kite keeps only a scrambled form of the password. Nobody can read it back, not even on this PC.

**Ask me first when someone is at the PC**

With this switch on, Kite looks at whether the mouse or keyboard was used in the last 2 minutes.
If so, a card says “… is connecting with your unattended password”. The PC is let in after 15
seconds unless you press **Decline**. **Let them in now** skips the wait.

**To connect from a trusted PC**

1. Connect to the PC by its Kite ID as usual. See [10. Connect](#10-connect).
2. In the connecting window, leave the code field empty and type the password under
   **Or the unattended password of …**.
3. Press **Continue**.

The password field is only there when the other PC trusts the PC you are on, unattended access is
on there, and it is within the hours that were set.

**What you see on the PC that was reached**

- The orange bar, as in every session.
- A Windows notification that says who connected. When nobody was at the PC to be asked, a
  second one says they came in with your unattended password.
- A line on the **Sessions** page.

**Wrong passwords**

Each wrong password is shown in a Windows notification and written on the **Sessions** page. Five
wrong passwords lock the password for a minute. Each further lock is twice as long, up to an
hour. A right password starts the count again. The one-time code keeps working while the password
is locked.

**Things that turn it off**

- **Allow connections: Off** on the Connect page.
- A settings file that was changed outside Kite. Kite ignores it and unattended access is off.

## 20. Trusted devices

Only a trusted PC can use the unattended password. Everyone else needs the one-time code and your
Allow.

A PC can be trusted when both of these are true:

- It is in your address book.
- Kite knows its key: you have had a session with it while it was in your address book, or you
  saved it from **Recent** after a session.

**To trust a PC**

1. Open the **Unattended access** window. See [19. Unattended access](#19-unattended-access).
2. Type the password into **Current password**.
3. At the bottom, choose the PC from the list.
4. Choose its level. A trusted PC always gets this level, whatever it asks for.
5. If you want, give hours in the two small fields, like `09:00` and `18:00`. Leave both empty for
   any time of day. Hours can run through midnight, like `22:00` and `06:00`.
6. Press **Trust**.

The PC now shows under **Trusted PCs** with its Kite ID, its level and its hours.

**To stop trusting a PC**, type the current password and press **Remove** beside it. Pressing
**I think this is a scam** in a session with that PC also takes it off the list, without the
password.

**To change a PC's level or hours**, remove it and trust it again.

A trusted PC is treated like any other PC, and has to use the one-time code, when:

- it comes outside its hours;
- another PC answers for its Kite ID with a different key;
- the password is locked after five wrong tries.

If the window says “That PC can't be trusted yet: connect to it once first, so Kite knows its
key”, have a session with that PC while it is in your address book, and try again.

## 21. The Kite service, and restarting the other PC

The Kite service is an optional part of Kite that runs as part of Windows. With it, Full access can
do more on this PC.

**What it does**

- With Full access, the picture keeps coming while Windows shows an admin prompt or the
  Ctrl+Alt+Del screen. Without the service, the other person only gets a message, and someone at
  the PC has to answer.
- The helper can send Ctrl+Alt+Del to this PC, from **Keys** on the toolbar or from the command
  palette.
- The helper can restart this PC with **Restart and reconnect…** (see below).
- Files in such a session are read and written as the person signed in at this PC, in their own
  folders and with their rights. While nobody is signed in, files are refused.
- While someone is connected, the service shows an orange bar of its own. A click on it ends every
  session.
- This PC keeps its Kite ID when the service is installed.

So far this was tried on one PC: the picture kept coming over an admin prompt and over the
Ctrl+Alt+Del screen, and Ctrl+Alt+Del sent from the other side reached Windows. Answering an admin
prompt with clicks from the other PC has not been tried yet.

**Not tried yet:** connecting to a PC at the sign-in screen after a restart, with nobody signed in,
and a real restart followed by Kite connecting again. The service is made for that too, but in
this version it has not been tried, so don't count on it.

**To install or remove it**

The service can only be installed on a Kite that was installed for all users of the PC.

- When installing Kite for all users, tick **Install the Kite service** in Setup. See
  [2. Run once or install](#2-run-once-or-install).
- Or open **Settings**, **Unattended**, and press **Install or remove** beside **Kite service**.
  End every session first. Windows asks for an administrator's permission.

If Kite was installed for you only, Kite says so and tells you to run the installer again and
install it for all users. Removing the service works the same way, from the same key.

**Restart and reconnect**

When the other PC has the Kite service, you have Full access, and you connected with its unattended
password:

1. Press **Keys** on the toolbar and choose **Restart and reconnect…**.
2. Kite says what will happen: Windows there restarts in 10 seconds, with a message for whoever is
   there, and anything not saved there is lost. Press **Yes** to go on.

The session window says the PC is restarting. Kite then looks for that PC for up to 5 minutes and
connects again by itself with the same unattended password. The password is kept in memory for
that session only. Windows tells you when the PC is back, or when Kite stopped waiting.

When you connected with a one-time code, the menu shows this item greyed out, with “only when
connected with the unattended password”.

A real restart followed by Kite connecting again has not been tried yet. Before it comes back,
someone may have to sign in to Windows on that PC.

## 22. The address book

The address book holds the PCs you connect with, each under a name you choose.

![The Address book page with four PCs in two groups](images/address-book.png)

**To add a PC**

1. Open **Address book** and press **Add a PC**.
2. Type its **Kite ID**.
3. Give it a **Name**. A **Group**, such as Family or Office, and a **Note** are optional.
4. Press **Save**.

You can also press **Save** beside a PC under **Recent** on the Connect page.

**What each line shows**

- The name, with the Kite ID and your note under it.
- A dot: green when the PC was online the last time Kite asked. Kite asks when it starts and when
  you change the address book.
- The level the PC had in its last session, or Control if there has been none yet. Kite asks for
  this level the next time you connect to it, and selects it on the accept card when that PC
  connects to you.
- **…** for **Edit**, **Copy the Kite ID** and **Remove from the address book**.
- **Connect**.

PCs are listed under their group. **Search names and IDs** also finds groups and notes.

**The device key**

After the first session with a saved PC, Kite remembers that PC's key. **Edit** shows it as four
short groups under **Device key**. If that PC later shows a different key, Kite warns you in red:
on the accept card when it connects to you (see [5. Let someone in](#5-let-someone-in)), and in
the session window when you connect to it (see [11. The toolbar](#11-the-toolbar)).

**Export and import**

- **Export** saves the address book as a file, to keep or to move to another PC. It holds each
  PC's name, Kite ID, device key, group, note and level. The **Recent** list is not in it.
- **Import** adds the PCs from an exported file. Kite first says how many will be added. A PC that
  is already in your address book stays exactly as it is. A PC that is in your address book with a
  different key is left out: check it with its owner first.

**Changed outside Kite**

Kite seals the address book file with a key that only your Windows account can open. If anything
but Kite changes the file, the Address book page says so, and Kite stops using the device keys in
it, because one could have been swapped for someone else's. Each PC's key is remembered again the
next time you connect: check with its owner that it is really them.

**What the address book is used for**

- **Only my address book** under **Allow connections** lets in only the PCs listed here.
- A PC that is not listed here gets the red warning on the accept card and is not offered Full
  access.
- Only a PC listed here can be trusted for unattended access.

The list is kept on this PC only and is never sent to zylio.

# Part 6. Settings

## 23. Settings: General

Open **Settings** at the bottom left of the window, or press Ctrl+, (Ctrl and the comma key).

How the Settings page works:

- The sections are listed on the left. Click one to see its settings.
- **Search settings** finds a setting by any of its words, in every section.
- Nothing is kept until you press **Save**. When you change something, “Not saved yet” appears at
  the top with **Undo** and **Save**. **Undo** puts back everything you have not saved.

![The General section of Settings](images/settings-general.png)

| Setting | What it does |
|---|---|
| **Your name shown to others** | The name other people see on their accept card, marked as the name you gave. Leave it empty to use this PC's Windows name. |
| **Start Kite with Windows** | On: Kite starts when you sign in to Windows and waits by the clock. It shows what Windows really does, also if the installer or Windows' own settings changed it. In a Kite that isn't installed, such as **Run Kite once**, it does nothing. |
| **Close to the tray** | On: closing the window keeps Kite running by the clock. Off: closing the window quits Kite, unless a session is running. |
| **Tell me when a session starts and ends** | Always on. Windows shows a notification every time. |

## 24. Settings: Security

| Setting | What it does |
|---|---|
| **Allow connections** | Who may ask to connect to this PC: **Ask me every time**, **Only my address book** or **Off**. It is the same choice as on the Connect page. |
| **Never offer Full access to devices not in my address book** | On: Full access is greyed out on the accept card for a PC you have not saved, until you tick “I know this person”. Off: Full access can be chosen for anyone. |
| **Scam warning on every accept card** | Always on. It is red when the PC is not in your address book. |
| **Keep the session log for** | 30, 90 or 365 days. Older lines are no longer shown, and they are removed from this PC the next time Kite starts. |
| **Keep chat in the session log** | Off to begin with. On: what both sides type in chat is written in that session's details on the **Sessions** page, on this PC only. It is also in **Export as text**. |
| **Blocked PCs** | **Show** lists the PCs you reported as a scam. They are turned away when they ask to connect. **Unblock** lets one ask again. |

The one-time code has no setting: Kite always makes a new one after every session and every 30
minutes. See [3. Your Kite ID and code](#3-your-kite-id-and-code).

## 25. Settings: Unattended

![The Unattended section of Settings](images/settings-unattended.png)

| Setting | What it does |
|---|---|
| **Unattended access** | **Set up** opens the Unattended access window, where you set the password and choose the PCs you trust. See [19. Unattended access](#19-unattended-access). |
| **Kite service** | **Install or remove** installs or removes the Kite service. It needs an administrator. See [21. The Kite service, and restarting the other PC](#21-the-kite-service-and-restarting-the-other-pc). |

## 26. Settings: Display and quality

| Setting | What it does |
|---|---|
| **Quality when a session starts** | **Sharp**, **Balanced** or **Smooth**: the mode a session window opens with. You can change it on the toolbar during the session. See [13. Quality](#13-quality). |
| **Frame-rate limit** | **30** or **60**: the most frames a second this PC sends when someone sees its screen. Lower it on a slow line or an old PC. |

## 27. Settings: Files

| Setting | What it does |
|---|---|
| **Save received files in** | The folder offered on the accept card when someone sends you files without a session. Type the whole path, like `D:\Downloads\Kite`. Empty means the Kite folder inside Downloads. |
| **Ask where to save every time** | Off to begin with. On: when someone sends you files, Kite asks for the folder before it accepts them. See [16. Send files without the screen](#16-send-files-without-the-screen). |
| **Keep unfinished transfers for** | 1, 7 or 30 days. Unfinished copies older than that are removed, so they can no longer carry on. See [17. Resume](#17-resume). |
| **Relay speed cap** | 1, 2, 4 or 8 MB/s, 4 to begin with. When a session goes through the relay, files this PC sends move no faster than this. Direct connections are never held back. See [32. Network and relay](#32-network-and-relay). |

## 28. Settings: Network

| Setting | What it does |
|---|---|
| **Use the relay when a direct line is blocked** | On to begin with. On: when the two PCs can't reach each other directly, Kite goes through the relay. What passes through it is still encrypted end to end. Off: a connection that can't be made directly fails. |

See [32. Network and relay](#32-network-and-relay).

## 29. Settings: Languages and look

| Setting | What it does |
|---|---|
| **Language** | **Match Windows** or one of 51 languages, each in its own name, from **English** and **اردو · Urdu** to **Yorùbá · Yoruba**. Match Windows uses the language Windows is set to, or English if Kite doesn't have it. Kite changes language when you press **Save**. Urdu, Arabic, Persian, Pashto and Punjabi turn the whole window right to left. Kite IDs and codes still read left to right. |
| **Theme** | **Light**, **Dark**, **High contrast** or **Match Windows**. You see the change at once. Press **Save** to keep it. |
| **Text size** | **Small**, **Default** or **Large**. Everything in the window gets bigger or smaller. You see the change at once. Press **Save** to keep it. |

> Tip: The round key at the top right of the window switches between light, dark and high
> contrast, and keeps your choice without pressing Save.

## 30. Settings: Updates

![The Updates section of Settings](images/settings-updates.png)

| Setting | What it does |
|---|---|
| **Check for updates** | On to begin with. On: Kite looks for a newer version when it starts and every few hours. Nothing pops up: when there is one, an **Update ready** key shows at the top of the window. |
| **Kite 0.1.7** | The version you have. |
| **Check for updates now** | **Check now** looks straight away. If there is a newer Kite, you see what is new before anything is downloaded; if not, Kite says you have the newest. |

See [35. Updates](#35-updates).

## 31. Settings: About

![The About section of Settings](images/settings-about.png)

This section shows Kite's version and who makes it.

- **User guide**: **Open** shows this guide on zylio.net in your browser.
- **Support zylio**: **Open** shows a page in your browser where you can support zylio. Kite is
  free for everyone, businesses included.
- **Logs**: **Open folder** opens the folder with Kite's logs, `%APPDATA%\Kite\logs`. `engine.log`
  says which graphics chip and video encoder Kite used and what didn't work, which explains a
  black screen. With the Kite service, its log is copied in as `engine (service).log`. Logs never
  hold your screen, keys, chat or file names, and Kite never sends them anywhere: if you want
  help, you choose whether to send one.

# Part 7. Help

## 32. Network and relay

Kite first tries a direct connection between the two PCs. When a direct line is blocked, which
happens on some office networks and some mobile data, Kite goes through a relay that zylio's
server hands out. The relay only passes the connection on: everything in it is still encrypted
end to end, and the relay can't read the picture, the keys, the chat or the files.

Kite reaches the relay over UDP. When a network blocks that, Kite tries TLS on port 443, then TCP.

You see how you are connected:

- The padlock on the session window's toolbar is green for direct and amber for the relay. Point
  at it to read which.
- The **Sessions** page says **Direct** or **Relay** for each session.

The relay can be switched off under **Settings**, **Network**. Then a connection that can't be made
directly fails.

Through the relay, the files this PC sends move at up to 4 MB/s. You can change that under
**Settings**, **Files**, **Relay speed cap**. The picture, the mouse and the keys are not slowed
by it, and direct connections are never held back.

zylio's server gives each PC a share of the relay every day, and the relay as a whole a budget
every month, so that it stays free. When a share or the budget is used up, the server gives no
relay for a while and Kite says **Only direct connections are possible right now** at the bottom
left of the window. PCs that can reach each other directly still connect. Kite asks the server
again every 10 minutes, and the line goes back to normal once the relay is available again.

So far the relay has been tried on one PC, with a test relay, over UDP, TLS and TCP. It has not
been tried yet with two PCs on real networks.

Kite tests your network when it starts and every 30 minutes. The line at the bottom left of the
window gives the result.

| Line | What it means |
|---|---|
| Starting up | Kite is not ready yet. |
| Direct connections work on this network | Direct connections should work from here. |
| This network may block direct connections. Connecting to some PCs can fail on it. | A direct connection will probably not work from this network. Kite uses the relay if it is on. |
| Only direct connections are possible right now | zylio's relay isn't available at the moment. PCs that can reach each other directly still connect. |
| Only direct connections are possible right now, and this network may block them. Connecting to some PCs can fail. | Both: no relay for now, and this network may block direct connections. Try again later, or use another network. |
| Can't reach the zylio server, so other PCs can't find this one. Check the internet connection. | Kite can't reach the server that introduces two PCs. No PC can connect to or from this one until it is back. |
| Kite's engine is missing. Install Kite again. | A part of Kite is missing from its folder. |

What you can try when connecting doesn't work:

- Check that **Use the relay when a direct line is blocked** is on, on both PCs.
- Use another network on one of the two PCs.
- Check that the PC is online at all.

## 33. If something goes wrong

**When connecting doesn't work**, the connecting window says why.

| What Kite says | What to do |
|---|---|
| … isn't online. Ask someone there to open Kite, or to turn the PC on. | Kite has to be running on the other PC, and both PCs need the internet. Check the Kite ID too. |
| … declined. You can ask again when they are ready. | Talk to them, then connect again. |
| Nobody answered at …. The request closes by itself after 30 seconds. | Ask them to watch for the card in the middle of their screen, then connect again. |
| … isn't taking connections right now. It is switched off in their Kite. | Ask them to choose **Ask me every time** under **Allow connections**. |
| … only lets in PCs from its address book. Ask them to add this PC. | Give them your Kite ID so they can add it. |
| … has blocked this PC. | Someone there reported a session with this PC as a scam. Only they can unblock it, under **Settings**, **Security**, **Blocked PCs**. |
| … is busy with other requests. Try again in a moment. | Wait a little and connect again. |
| That code isn't right. Ask for the code on their Kite window and type it again. | Codes never contain 0, 1, I, L or O. The code may also have changed since they read it to you. |
| That code was wrong too many times, so it was thrown away. Ask for the new code. | Ask them to read the new code from their Kite window. |
| That password isn't right. Check it and try again. Five wrong tries lock it for a while. | This is the unattended password of the other PC. |
| Too many wrong passwords were tried, so … takes none for a while. Use the one-time code, or try later. | The first lock is one minute. Each further one is twice as long, up to an hour. |
| … doesn't take a password from this PC. Use the one-time code, or ask them to trust this PC in Unattended access. | See [20. Trusted devices](#20-trusted-devices). |
| The two PCs have different versions of Kite. Update Kite on both to connect. | Use the same version of Kite on both PCs. See [35. Updates](#35-updates). |
| The connection could not be verified, so Kite closed it. Nothing was seen or touched. Try again. | Connect again. |
| The connection dropped before it was ready. Try again. | Connect again. If it keeps happening, see [32. Network and relay](#32-network-and-relay). |
| Only direct connections are possible right now, and … can't be reached directly from this network. Try again later, or from another network. | The two PCs needed the relay, and zylio's relay isn't available at the moment. See [32. Network and relay](#32-network-and-relay). |
| Connecting to … didn't work. Try again. | The two PCs could not connect, directly or through the relay, or something else failed. See [32. Network and relay](#32-network-and-relay). |

**Other messages in the main window**

| What Kite says | What to do |
|---|---|
| That isn't a Kite ID yet. It has 9 digits, like 310 552 948. | Check the number. |
| That is this PC's own Kite ID. | Type the other PC's ID. |
| You are already connected to that PC. | Look for the session window that is already open. |
| Kite is still starting. Try again in a moment. | Wait until the Connect page shows your Kite ID. |
| “Getting your Kite ID” does not go away | Kite can't reach the zylio server. Check your internet connection. |
| Kite's engine is missing. Install Kite again. | A part of Kite is missing from its folder. Put Kite on the PC again. |

**During a session**

- **The picture stopped and a line talks about an admin prompt or the lock screen.** Windows is
  showing something on the other PC that Kite can't show without the Kite service. Ask someone
  there to answer it.
- **Your mouse and keyboard do nothing.** Look at the line under the toolbar. Either you have View
  only, or the other person paused your input.
- **A click does nothing on one window.** The line under the toolbar says why. Clicks on Kite's
  own window on the other PC stay there for the person at that PC. A window that runs as
  administrator (Task Manager, an installer) can be clicked only when the Kite service is
  installed on that PC.
- **“The connection dropped. Reconnecting by itself…”** Wait up to a minute. If it doesn't come
  back, the session ends and you can connect again with a new code.
- **A red line says the PC shows a different key.** See [11. The toolbar](#11-the-toolbar).
- **Copy and paste between the PCs does nothing.** Text needs Control or higher, files need
  Control + files or Full access, and the clipboard key on the toolbar has to be on. Nothing is
  shared while the session is paused.
- **The Files key is greyed out.** You need Control + files or Full access. Press **Ask for more**.

**With files**

| What Kite says | What to do |
|---|---|
| The other PC allows this only at “Control + files” or “Full access”. Ask them to change the level. | Press **Ask for more**, or ask them to press **Change level**. |
| Open a folder on … first: that is where the files go. | Open a folder on the side the files are going to. The list of drives is not a folder. |
| Windows doesn't let Kite open that folder. | Choose another folder. |
| That folder isn't there any more. / That isn't there any more. | Press the key that looks at the folder again. |
| That name can't be used. Names can't contain \ / : * ? " < > \| | Choose another name. |
| Something with that name is already there. | Choose another name. |
| It couldn't be renamed. It may be open in a program. / It couldn't be deleted. It may be open in a program. | Close the file on that PC and try again. |
| Done, but … files didn't make it | Copy those files again. |
| Didn't work | Copy the files again. |

**With unattended access**

| What Kite says | What to do |
|---|---|
| That isn't the current password. Nothing was changed. | Type the current password into the top field, then make the change again. |
| The password needs at least 10 characters. | Choose a longer password. |
| That PC can't be trusted yet: connect to it once first, so Kite knows its key. | See [20. Trusted devices](#20-trusted-devices). |
| Give both times, like 09:00 and 18:00, or leave both empty. | Fill in both hours or neither. |
| Too many wrong passwords were tried. Unattended access is locked for … | Wait. The one-time code still works. |

**With the Kite service**

| What Kite says | What to do |
|---|---|
| End the sessions first. Installing or removing the service restarts Kite's engine. | End every session, then press **Install or remove** again. |
| The Kite service needs Kite installed for everyone on this PC. … | Run the Kite installer again and install for all users. |
| Nothing was changed: Windows' question was answered No. | Windows asked for an administrator's permission and got No. Try again and answer Yes, or ask an administrator. |

## 34. Keyboard shortcuts and the command palette

**In the main window**

| Keys | What they do |
|---|---|
| Ctrl+N | Puts the cursor in the Kite ID field |
| Enter, in the Kite ID field | Connects |
| Ctrl+K | Opens the command palette |
| Ctrl+Shift+F | Send files |
| Ctrl+, | Opens Settings |

**On the accept card**

| Keys | What they do |
|---|---|
| 1, 2, 3, 4 | Choose View only, Control, Control + files, Full access |
| Enter | Allow |
| Esc | Decline |

**In the connecting window**

| Keys | What they do |
|---|---|
| Enter, in the code or password field | Continue |
| Esc | Cancel |

**In a session**

| Keys | What they do |
|---|---|
| Windows key, Alt+Tab, Ctrl+Esc, Alt+Esc | Go to the other PC while the picture has the keyboard |
| F11 | Full screen on and off, while the toolbar or the chat has the keyboard |
| Ctrl+W | Ends the session, while the toolbar or the chat has the keyboard |
| Enter, in the chat field | Sends the message |

**The command palette**

Press Ctrl+K in the main window and type a few letters of what you want to do. Up and Down choose a
line, Enter does it, Esc closes the palette. It only lists what can be done right now:

- **Connect to…**, **Send files to…**, **Copy my Kite ID** and **Make a new one-time code**.
- Open the address book, the Files page or the sessions log, and each section of Settings.
- For each session: end it. For a session you are helping in: choose the quality, choose a
  screen or all screens, and **Send Ctrl+Alt+Del** where the other PC has the Kite service and you
  have Full access.

## 35. Updates

Kite looks for a newer version a little after it starts and every four hours after that, unless
you switched off **Check for updates** in [30. Settings: Updates](#30-settings-updates). The only thing
Kite sends when it looks is the request itself.

Nothing pops up. When a newer version is there, an **Update ready** key shows at the top of the
window. Press it to see what is new. If you missed a few versions, it shows what each of them
brought, newest first. Then:

- **Download and install**: Kite downloads the new version and checks that zylio signed it. If the
  check fails, Kite deletes the download and installs nothing. If it passes, Kite closes, the new
  version is put in place, and Kite opens again.
- **Later**: nothing happens now. The key stays.
- **Skip this version**: Kite doesn't offer this version again.

A Kite that wasn't installed with the installer can't replace itself. It tells you to get the new
version from zylio.net.

Both PCs have to use versions of Kite that understand each other. If they don't, connecting stops
with “The two PCs have different versions of Kite.”

## 36. Uninstalling

If you used **Run Kite once**, nothing was installed and there is nothing to uninstall.

If you installed Kite:

1. Open Windows **Settings**, then **Apps**, then **Installed apps**.
2. Find **Kite** and choose **Uninstall**.

This stops Kite, removes the Kite service if it was installed, and removes Kite's program folder,
its Start menu entry, its desktop icon and the entry that starts it with Windows.

Kite's own data stays on the PC, in the Kite folder in your AppData (`%APPDATA%\Kite`): your
settings, the address book, the sessions log, the unattended access settings, notes about
unfinished copies, and this PC's key. This is also true after **Run Kite once**. Delete that
folder yourself if you want it gone. This PC's Kite ID belongs to the key in that folder, so
without it the PC gets a new Kite ID the next time Kite runs.

If the Kite service was installed, the PC's key and the unattended access settings are also kept
in `%PROGRAMDATA%\Kite`, a folder only administrators can open.

## 37. Words you will see

| Word | What it means |
|---|---|
| **Kite ID** | The 9-digit number of a PC, like `482 913 076`. A PC keeps its ID. |
| **One-time code** | 6 characters, like `7Q4-K2M`, that someone needs together with the Kite ID to ask to connect. A new one is made after every session and every 30 minutes. |
| **Invite** | The message **Copy invite** makes, with the Kite ID and the code in it. |
| **Session** | The time two PCs are connected. |
| **Accept card** | The card in the middle of the screen that asks whether someone may connect, and how much they may do. |
| **Access level** | How much the other person may do: View only, Control, Control + files or Full access. |
| **Session bar** | The orange bar at the top of the screen of the PC that is being helped. |
| **Toolbar** | The row of keys above the other PC's screen in the session window. |
| **Pause input** | Stops the other person's mouse and keyboard. They can still watch. |
| **Direct** | The two PCs talk straight to each other. |
| **Relay** | A server that passes a connection on when two PCs can't connect directly. What passes through it is still encrypted end to end. |
| **Unattended access** | Connecting to a PC with a password when nobody is there to press Allow. |
| **Trusted PC** | A PC from your address book that may use the unattended password. |
| **Kite service** | An optional part of Kite that runs as part of Windows, so that Full access can see admin prompts, send Ctrl+Alt+Del and restart the PC. |
| **Blocked PC** | A PC you reported as a scam. It is turned away when it asks to connect. |
| **Device key** | What Kite uses to tell that a PC is the same PC as last time. It is shown as four short groups of letters and digits. |
| **Address book** | Your own list of PCs, kept on this PC only. |
| **Recent** | The last PCs you were connected with, on the Connect page. |
| **Command palette** | The list of everything Kite can do right now, opened with Ctrl+K. |
| **Transfer** | One copy of files or folders from one PC to the other. |
| **`.kitepart`** | The end of a file's name while it is still arriving. |
| **Tray** | The row of small icons by the clock, where Kite waits when its window is closed. |
| **Engine** | The part of Kite that makes the connection and carries the picture, the keys and the files. It is the file `kite-engine.exe` beside Kite. |

## 38. Get help

- This guide is on zylio.net. In Kite, open **Settings**, then **About**, and press **Open**
  beside **User guide**.
- For anything this guide does not answer, go to zylio.net.
- If the picture stays black, send the logs from **Settings**, **About**, **Logs** on the PC that
  is shown: they say which graphics chip and encoder were tried.
- When you ask for help, it is useful to say what Kite said, word for word, and which version you
  have. The version is under **Settings**, **About**.
- **Export as text** on the **Sessions** page saves the log of your sessions as a text file. It
  holds the names and Kite IDs of the PCs you were connected with, the times and the levels, and
  chat if you keep chat in the log. Read it before you send it to anyone.
