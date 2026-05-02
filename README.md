# Voice-Wise Codex Pets

Meet **Voxie**, the tiny Codex companion for the Voice-Wise workspace.

Voxie was designed around our desktop VICE / LiveType project: a global-hotkey dictation overlay that lives close to the keyboard, clipboard, and everyday developer flow. The pet is a small monitor-shaped voice assistant with waveform bars, a screen face, microphone-like ears, keyboard feet, and a few quiet engineering details from the stack we use every day: Rust, JavaScript / TypeScript, Python, and desktop app craft.

![Voxie base mascot](assets/voxie-base.png)

## Why Voxie Exists

Voice-Wise works on tools that make voice feel native on the desktop. Voxie turns that idea into a small visible companion:

- **Voice-first identity**: waveform bars and microphone cues point back to dictation and speech input.
- **Desktop-native feeling**: the monitor body, keyboard feet, and compact silhouette make Voxie feel like it belongs in a workbench, not on a marketing page.
- **Project-shaped details**: Rust, JavaScript / TypeScript, and Python show up as small accent pieces instead of loud logos.
- **Codex pet style**: Voxie is built as a compact animated spritesheet, ready to live inside Codex.

## Preview

The full spritesheet includes idle, running, waving, jumping, failed, waiting, and review states.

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
  voxie-base.png
  voxie-contact-sheet.png
pets/
  voxie/
    pet.json
    spritesheet.webp
```

## 中文说明

**Voxie** 是 Voice-Wise 的 Codex 小宠物，灵感来自我们的核心桌面项目 VICE / LiveType。

我设计它的时候没有把它做成一个泛泛的“程序员吉祥物”，而是让它更像一个真的住在桌面工作区里的语音输入伙伴：小电脑身体、屏幕表情、顶部波形条、麦克风耳朵和键盘脚，直接对应 LiveType 的全局热键听写、剪贴板粘贴和桌面浮层体验。

它身上的小细节也来自我们的日常技术栈：

- 铜色齿轮：Rust / Tauri 的底层桌面能力。
- 黄色芯片：JavaScript / TypeScript 的前端与交互层。
- 蓝黄线缆：Python 工作流与工具脚本。
- 波形条：Voice-Wise 最核心的语音输入身份。

使用方式很简单：把 `pets/voxie` 复制到本机的 `~/.codex/pets/voxie`，然后重启 Codex 并选择 Voxie 即可。

## Credits

Voxie was hatched for Voice-Wise with Codex, based on the team's VICE / LiveType desktop voice workflow.
