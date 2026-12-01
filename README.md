# Lower Thirds

A free, browser-based tool for making on-brand lower-third name cards for video. Type a name and title, pick colors straight from your logo, and export a transparent PNG that drops onto your timeline in CapCut, Premiere, Final Cut or DaVinci Resolve.

No install, no account, no build step. Everything runs in your browser; nothing is uploaded anywhere.

![Screenshot](docs/screenshot.png)

## Features

- **Live preview** on a sample frame, a transparent checkerboard, or your own video frame.
- **Colors from your logo:** upload a logo and the tool pulls out its main colors. Click a swatch to use it as the accent (border, rule and highlight text) or as the name color, or pick any custom color.
- **Accent styles:** *Logo stripes* (the border and rule use all your logo colors) or *Solid accent*.
- **Light or dark card:** the dark card uses the darkest color in your logo.
- **Logo styles:** as is, inside a white circle badge, or hidden. Square logos default to the circle badge.
- **Frame sizes:** 9:16 (1080×1920), 16:9 (1920×1080) and 1:1 (1080×1080).
- **Positions:** bottom left, lower middle, top left, bottom right, plus a card size slider.
- **Two exports:** a full-frame transparent PNG with the card already in place, or a cropped card-only PNG for thumbnails and covers.
- **English and Chinese** interface; Chinese names and titles render with Noto Sans SC.
- Your last settings are remembered in your browser.

## Presets

- [`beyond-harvard/`](beyond-harvard/) is the English lower-third template for the Beyond Harvard podcast: crimson card, round Beyond Harvard logo, fixed brand styling. Live at `/lower-thirds/beyond-harvard/` once GitHub Pages is on.

## Use it

Open the GitHub Pages link for this repository, or download the repo and open `index.html` in any modern browser.

In your editor, place the full-frame PNG on a track above the video. A typical timing is about 3 seconds, with a 0.3 s fade in and out.

## Host it on GitHub Pages

1. Push this repository to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save.
4. After a minute your tool is live at `https://<your-username>.github.io/<repo-name>/`.

## Change the default logo

The logo shown on load lives in `assets/default-logo.js` as a data URI, so the page also works when opened straight from disk. To use your own:

```bash
python3 -c "import base64,sys;print('window.DEFAULT_LOGO = \"data:image/png;base64,'+base64.b64encode(open(sys.argv[1],'rb').read()).decode()+'\";')" my-logo.png > assets/default-logo.js
```

A transparent PNG about 360 px wide works best.

## Files

```
index.html              the whole app (HTML, CSS and JavaScript)
assets/default-logo.js  default logo as a data URI
assets/lunaryx-icon.png Lunaryx icon (transparent)
assets/lunaryx-logo.png Lunaryx stacked logo (transparent)
beyond-harvard/         Beyond Harvard preset (self-contained page)
docs/screenshot.png     README screenshot
```

## License

The code is released under the [MIT License](LICENSE). The Lunaryx and Beyond Harvard names and logos are trademarks of their owners and are not covered by the MIT License; replace them with your own branding if you fork this project.

---

## 中文说明

一个免费的网页工具，用来给视频快速制作统一风格的人物姓名条（lower third）。输入名字和身份，从 logo 里取色，导出透明 PNG，直接拖进剪映、Premiere、Final Cut 或达芬奇使用。不用安装、不用注册，所有处理都在浏览器里完成，不会上传任何文件。

**主要功能**
- 实时预览：示例画面、透明底，或者上传自己的视频截图。
- 从 logo 自动取色：上传 logo 后自动提取主要颜色，点一下就能设为强调色（边框、短线、高亮词）或名字颜色，也可以自选颜色。
- 强调色样式：Logo 彩条（用 logo 的全部颜色）或单色。
- 浅色 / 深色卡片：深色卡片自动使用 logo 里最深的颜色。
- Logo 样式：原样、白色圆形底、隐藏。
- 画幅：9:16、16:9、1:1；位置：左下、中下偏上、左上、右下，并可调整卡片大小。
- 导出：全画面透明 PNG（姓名条已在对应位置），或裁切好的单独卡片。
- 中英文界面切换，中文名字和身份用思源黑体（Noto Sans SC）显示。

**预设：**`beyond-harvard/` 文件夹是 Beyond Harvard 播客的英文姓名条模板（酒红卡片、圆形 logo、固定品牌样式）。

**用 GitHub Pages 发布：**仓库 Settings → Pages → Deploy from a branch → 选 `main` 和 `/ (root)` → 保存，一分钟后即可通过 `https://<用户名>.github.io/<仓库名>/` 访问。
