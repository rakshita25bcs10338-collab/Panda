# 🐼 Panda

A cute floating desktop panda that keeps your daily tasks on track and reminds you to drink water.

**[🌐 Website](https://rakshita25bcs10338-collab.github.io/Panda/)** · **[⬇️ Download for Mac](https://github.com/rakshita25bcs10338-collab/Panda/releases/latest/download/Panda.zip)**

## What it does

- A soft, chibi panda lives on your screen. Drag it anywhere and it remembers its spot.
- Click the panda to open a cozy cream task panel right next to it.
- Choose how many task slots you want (1 to 8) and set a daily check-in time.
- After the check-in time, if tasks are unfinished, the panda wakes up and follows your cursor.
- Finish everything and the panda puts on a party hat. 🎉
- Forget to drink water and a boba panda floats to your cursor with a drink. 🧋
- The window is transparent, always on top, and click-through everywhere except the panda and the panel.

## 💧 Water reminder (new in v1.1)

Panda can remind you to drink water. A boba panda floats to your cursor at the times you choose.

- Open ⚙ Settings → **Water reminder**
- Choose how often (every 15 minutes to 8 hours) and the hours it should remind you, for example 9:00 AM to 9:00 PM
- Click the panda when it arrives, then tap **I drank water**. Panda counts your glasses each day
- Not now? Tap **In 10 min** to snooze, or **Skip**
- Press **Test it now 💧** to see it in action

## Install (Mac, Apple Silicon)

1. Download `Panda.zip` from the [latest release](https://github.com/rakshita25bcs10338-collab/Panda/releases/latest).
2. Unzip it and drag **Panda** into your **Applications** folder.
3. Right-click Panda, choose **Open**, then click **Open** again. (macOS asks because the app isn't signed.)

To quit, click the panda, then ⚙, then **Quit Panda**.

**If macOS says "Panda is damaged and can't be opened":** the app isn't broken, macOS just flags downloaded apps that aren't signed. Open Terminal and run this, then open Panda again:

```bash
xattr -cr /Applications/Panda.app
```

(If you haven't moved it to Applications yet, use `xattr -cr ~/Downloads/Panda*` instead.)

## Run from source

You need [Node.js](https://nodejs.org) 18 or newer.

```bash
npm install
npm start
```

To build the app yourself:

```bash
npm run package
```

## Built with

Electron Forge, Vite, TypeScript, React and electron-store.

## Credits

Inspired by the open-source [no-cap](https://github.com/audreypork/no-cap) project.
