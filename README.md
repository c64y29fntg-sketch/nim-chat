# NIM Chat

A private, local chat app for macOS (Apple Silicon) that talks to the models on [NVIDIA NIM](https://build.nvidia.com/) with your own free API key.

This repository only hosts the releases. Download the latest version under **[Releases](../../releases/latest)**.

## Features

- Chat with the current NVIDIA NIM models; automatic top picks for reasoning, code, vision and more
- Your chats stay on your Mac; the API key is stored encrypted in the macOS keychain
- Attach PDFs and text files, export chats as PDF, back up and import chats
- Optional web search (only when a question needs current information)
- Optional Mac features: create events, reminders and notes, read Mail and create drafts (never sends)
- Auto mode for larger multi-step tasks, queue and fork while the model is working
- Connections: Claude (e.g. Claude Code) can hand off tasks to NIM Chat; ArtCraft/PhotoCraft for image editing
- English and German interface (follows your macOS language, or choose in Settings)
- Built-in updates: new versions are checked for signature and checksum before they are installed

## Install

1. Download `NIM-Chat-<version>-arm64.zip` from the latest release and unzip it.
2. Move **NIM Chat** into your **Applications** folder.
3. The app is not notarized by Apple. On first launch, right-click the app → **Open** → **Open**.
4. Paste your NVIDIA API key (free at [build.nvidia.com](https://build.nvidia.com/), starts with `nvapi-`).

## Updates

NIM Chat checks for new versions on start, and via *NIM Chat → Check for updates …*. Updates are only installed if they carry a valid signature; your chats, key and settings are kept.

## Requirements

macOS on Apple Silicon (M1 or newer).
