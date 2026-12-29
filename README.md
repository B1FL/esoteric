<div align="center">

# Esoteric

**Run AI models on your own PC. Chat, draw pictures, make video. Private by default.**

Windows 10 / 11 &nbsp;·&nbsp; Powered by llama.cpp &nbsp;·&nbsp; No account, no cloud, no subscription

</div>

---

## What it is

Esoteric is a small desktop app that makes running local AI easy. It finds your graphics card, installs the AI engine for you, helps you pick a model that fits your PC, and gives you a clean chat window. Everything runs on your own machine.

## Get it

1. Download the newest zip from [`downloads/`](downloads/).
2. Unzip it anywhere you like (a drive with plenty of free space is best, because models are large).
3. Double-click **Start Esoteric.bat**.

The first launch checks your PC, installs Node.js if you don't have it (Windows asks permission), installs the AI engine, and walks you through picking a first model. After that an **Esoteric** shortcut appears in the folder. Pin it to your taskbar if you like.

To remove it, delete the folder. Nothing else on your PC is changed.

## What you can do

| | |
|---|---|
| **Chat** | Talk to local models with thinking, tools and long chats. Works from your phone too, at home or away. |
| **Photos and videos** | Attach a picture or video and the AI can look at it, or use the file itself, like uploading it to a website for you. |
| **Connections** | Let the AI use sites you sign in to, like YouTube. Each account can be off, look only, or ask before every change. |
| **Esoteric Code** | Describe an app, website or script and your local AI builds it in a folder you choose. Plan, build and review modes, live preview, and it tests its own work: it opens the page or the Windows program, clicks through it and looks at the result. It can also draw the pictures a project needs. |
| **Always-on agent** | Give the AI a goal and it keeps working on it in rounds, keeps track of its numbers, and steps aside when you want to chat. |
| **Click to change** | Click something in the preview and say what should be different. |
| **Fix this** | One button that looks at what went wrong and repairs it. |
| **Save points** | Go back to how a coding project was before any request. |
| **You decide how much it asks** | Ask first, Auto-allow, or Full auto. |
| **Languages** | See which programming languages your PC has, and install or update them with one click. |
| **Project memory** | The AI keeps short notes for each project, so new chats already know how it runs and what you prefer. |
| **Live preview** | When the AI writes a web page, chart or document, it opens beside the chat and updates as you ask for changes. |
| **Versions** | Try a question a different way without losing the first answer. |
| **Temporary chat** | A chat that is never saved, with memory off. |
| **Ask from anywhere** | Press a shortcut in any program to have the AI explain, rewrite, translate or summarize the text or picture you selected. |
| **Scheduled jobs** | Have the AI do something at a set time, like a news summary every morning, and tell you when it is done. |
| **Activity log** | See everything the AI opened, changed, sent or ran, and undo file edits, moves and memories one by one. |
| **Phone approvals** | Get an encrypted alert when the AI needs your OK or finishes a long job, and answer from your phone. |
| **Follow along on your phone** | See which chats and coding jobs are working right now and open one to watch it live. |
| **Find models** | Search Hugging Face and download models with pause, resume and a disk-space check. |
| **Auto-tune** | Tests your PC and saves speed presets (fastest, balanced, huge context). A separate tuner finds the best settings for Mixture-of-Experts models. |
| **Images and video** | Draw pictures and make short videos with local models, and upscale them. |
| **Your files** | Share folders of PDFs, Word, Excel and notes. The AI searches and cites them. Nothing leaves your PC. |
| **Agents and tools** | Saved jobs for the AI, web search, memory and more. Also works with OpenCode if you use it. |
| **Statistics** | Hours run, power used, tasks done and average speed per model. |
| **Themes** | 18 looks, most with their own moving scene: flames, smoke, falling code, deep water and more. |
| **Backups** | Save, restore and roll back your whole setup. |
| **Privacy (Tor)** | Optionally send web search and page reading through Tor. |

## Staying up to date

Open **Menu → Updates**. The **Esoteric** row compares your version with the newest release listed in [`latest.json`](latest.json).

When you press **Update**, Esoteric:

1. downloads the new zip,
2. checks it against its SHA-256 checksum,
3. tests that the new files start,
4. saves a backup of your current setup,
5. replaces the program files only, then restarts.

Your chats, models, settings and pictures are never touched. Nothing updates by itself, and you can switch the automatic check off in the same window. Checking only asks GitHub for one small file, and no information about you or your PC is sent.

## What's in this repository

This repository is the download shelf the updater reads. It doesn't hold the app's source code.

```
latest.json                  newest version, zip address, checksum, change notes
downloads/Esoteric-vX.Y.zip  the program files for each release
README.md                    this page
```

## Needs

- Windows 10 or 11
- An internet connection for the first setup (everything runs offline afterwards)
- A graphics card with enough memory for the model you pick. Esoteric tells you what fits.

---

<div align="center"><sub>Esoteric keeps your AI on your machine.</sub></div>
