# Voice-Wise Codex Pets

[中文说明](README.zh-CN.md)

Meet **Voxie**, the tiny Codex companion for the Voice-Wise workspace.

Voxie was designed around our desktop VICE / LiveType project: a global-hotkey dictation overlay that lives close to the keyboard, clipboard, and everyday developer flow. The pet is a small monitor-shaped voice assistant with waveform bars, a screen face, microphone-like ears, keyboard feet, and a few quiet engineering details from the stack we use every day: Rust, JavaScript / TypeScript, Python, and desktop app craft.

![Voxie showcase](assets/voxie-showcase.png)

## Why Voxie Exists

Voice-Wise works on tools that make voice feel native on the desktop. Voxie turns that idea into a small visible companion:

- **Voice-first identity**: waveform bars and microphone cues point back to dictation and speech input.
- **Desktop-native feeling**: the monitor body, keyboard feet, and compact silhouette make Voxie feel like it belongs in a workbench, not on a marketing page.
- **Project-shaped details**: Rust, JavaScript / TypeScript, and Python show up as small accent pieces instead of loud logos.
- **Codex pet style**: Voxie is built as a compact animated spritesheet, ready to live inside Codex.

## Preview

Voxie ships as a Codex pet spritesheet with idle, running, waving, jumping, failed, waiting, and review states.

![Voxie idle animation](assets/voxie-idle.gif)

For a full QA view of every state:

![Voxie contact sheet](assets/voxie-contact-sheet.png)

## Install

Clone this repository, then copy the pet folder into your local Codex pets directory.

### Windows PowerShell

```powershell
git clone https://github.com/Voice-Wise/codex-pets.git
Copy-Item -Recurse -Force .\codex-pets\pets\voxie "$env:USERPROFILE\.codex\pets\voxie"
```

### macOS / Linux

```bash
git clone https://github.com/Voice-Wise/codex-pets.git
mkdir -p ~/.codex/pets
cp -R codex-pets/pets/voxie ~/.codex/pets/voxie
```

After copying, restart Codex if it was already running, then choose **Voxie** from your available custom pets.

## Repository Layout

```text
assets/
  voxie-showcase.png
  voxie-idle.gif
  voxie-base.png
  voxie-contact-sheet.png
pets/
  voxie/
    pet.json
    spritesheet.webp
```

## Credits

Voxie was hatched for Voice-Wise with Codex, based on the team's VICE / LiveType desktop voice workflow.
