# Voice-Wise Codex Pets

[English](README.md)

认识一下 **Voxie**，Voice-Wise 工作区里的 Codex 小宠物。

Voxie 的灵感来自我们的核心桌面项目 VICE / LiveType：一个围绕全局热键、桌面听写、剪贴板和开发者日常工作流设计的语音输入工具。所以它不是泛泛的“程序员吉祥物”，而是一只真的像住在桌面工作台里的语音伙伴。

![Voxie showcase](assets/voxie-showcase.png)

## 设计想法

设计 Voxie 时，我希望它一眼就能让人联想到 Voice-Wise 正在做的事情：

- **语音优先**：顶部的波形条、麦克风耳朵和屏幕表情都来自听写和语音输入。
- **桌面原生**：小电脑身体、键盘脚、紧凑轮廓，让它像是从 VICE / LiveType 的桌面浮层里走出来的。
- **项目技术栈**：铜色齿轮代表 Rust / Tauri 的底层桌面能力；黄色芯片代表 JavaScript / TypeScript 的交互层；蓝黄线缆代表 Python 工具流。
- **Codex 宠物风格**：它是小体积、像素感、可动画的 spritesheet，不是营销插画，也不是复杂 logo。

## 预览

Voxie 包含 idle、running、waving、jumping、failed、waiting、review 等 Codex 宠物状态。

![Voxie idle animation](assets/voxie-idle.gif)

完整动作 QA 图如下：

![Voxie contact sheet](assets/voxie-contact-sheet.png)

## 安装方式

克隆这个仓库，然后把 `pets/voxie` 复制到本机 Codex 的 pets 目录。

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

复制完成后，如果 Codex 已经在运行，重启 Codex，然后在自定义 pets 中选择 **Voxie**。

## 仓库结构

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

Voxie 是为 Voice-Wise 孵化的 Codex 宠物，基于团队的 VICE / LiveType 桌面语音工作流设计。
