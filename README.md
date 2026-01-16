# html-minecraft-3D
Minecraft 风格体素沙盒 MVP（WebGL）：WASD 移动/空格跳跃，鼠标锁定视角，左键破坏、右键放置，数字 1–4/滚轮切换方块。单文件 index.html，无外部资源。
Minecraft-like voxel sandbox MVP (WebGL): WASD move/Space jump, pointer-lock look, LMB break/RMB place, 1–4 or wheel to switch blocks. Single-file index.html, no external assets.

# VoxelCraft MVP (WebGL) / 体素沙盒 MVP（WebGL）

A single-file, no-dependency **Minecraft-like** voxel sandbox MVP that runs directly in the browser.

一个**单文件、零依赖**的 “Minecraft 风格”体素沙盒 MVP，打开浏览器即可游玩。

---

## Demo / 在线试玩（可选）
- GitHub Pages: `https://<your-username>.github.io/<repo-name>/`

> After enabling GitHub Pages (Settings → Pages), paste your URL here.  
> 开启 GitHub Pages（Settings → Pages）后，把链接填到这里。

---

## Features / 功能特性

### Core Gameplay / 核心玩法
- First-person movement + Pointer Lock look  
  第一人称移动 + 鼠标锁定视角（Pointer Lock）
- Raycast block interaction  
  射线选取方块交互
- **LMB** to break blocks (cooldown)  
  **左键**破坏方块（有冷却）
- **RMB** to place blocks (cooldown)  
  **右键**放置方块（有冷却）
- Block selection via **1–4** or mouse wheel  
  数字键 **1–4** 或 鼠标滚轮切换方块

### Technical / 技术要点
- **WebGL** rendering (no external libraries, no textures)  
  **WebGL** 原生渲染（无第三方库、无贴图）
- Voxel world grid + **chunk meshing** (16³) with dirty rebuild  
  体素网格 + **Chunk 网格生成**（16³），局部 dirty 重建
- Visible-face generation (culls hidden faces)  
  只生成可见面（邻块遮挡剔除）
- `requestAnimationFrame` + `deltaTime` (frame-rate independent motion)  
  `requestAnimationFrame` + `deltaTime`（不同刷新率一致）

---

## Quick Start / 快速开始

### Option A: Local (double click) / 本地双击运行
1. Download or clone this repository  
   下载或克隆本仓库
2. Open `index.html` in a modern browser (Chrome/Edge/Firefox)  
   用现代浏览器打开 `index.html`（Chrome/Edge/Firefox）
3. Click the canvas to capture mouse (Pointer Lock)  
   点击画面启用鼠标锁定（Pointer Lock）

> Note: Some browsers restrict Pointer Lock under `file://`.  
> If it doesn’t lock, try GitHub Pages or run a local server.  
> 注意：部分浏览器对 `file://` 下的 Pointer Lock 更严格，若失效可用 GitHub Pages 或本地服务器。

### Option B: Local server (recommended) / 本地服务器（推荐）
```bash
# Python 3
python -m http.server 8000
# then open: http://localhost:8000

