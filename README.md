# 🎄 冬夜来信 · 3D 互动圣诞贺卡

一张会发光、会飘雪、会冒礼物的 3D 互动圣诞贺卡——**单个 HTML 文件，双击即开，无需安装任何东西**。

移动鼠标，封面上的烫金会随光流转；轻点卡片，它缓缓打开，露出带邮戳、拱形插图和手写祝福的内页；翻开之后，还会不断有小礼物盒从两页之间冒出来。

<p align="center">
  <img src="screenshots/cover.jpg" width="420" alt="封面：烫金窗光与飘雪" />
  &nbsp;&nbsp;
  <img src="screenshots/open.jpg" width="520" alt="翻开后的内页与冒出的礼物" />
</p>

## ✨ 特性

- **真实 3D 纸艺**：基于 WebGL（three.js）的折页贺卡，可以轻点打开、按住左右拖动翻到背面，手机上单指即可操作
- **动态烫金**：封面上的金色边框、窗光、雪花与树顶星星会跟随鼠标（或陀螺仪）的光线流转反光
- **环境动效**：六角雪花飘落、窗内暖光呼吸、树顶星星光芒闪烁，点击灯光还会迸出火花
- **礼物贺客**：翻开贺卡后，六种配色的小礼盒（盒身、盖子、丝带、蝴蝶结俱全）会不断从两页升起
- **手写祝福**：内页祝福语与署名使用内嵌的中文书法字体，任何设备打开都不缺字
- **单文件交付**：图片、字体、渲染器全部内嵌在一个 HTML 里（约 2 MB），离线可用、可直接发送或托管
- **无障碍**：支持键盘操作（`O` 开卡、`T` 翻面、方向键切换）、屏幕朗读文案，并遵守系统的减弱动效设置

## 🚀 快速开始

1. 下载本仓库中的 `Christmas-Card.html`
2. 双击用浏览器打开（Chrome / Edge / Safari / Firefox 均可，手机浏览器同样支持）
3. 动动鼠标、点点卡片

> 💡 想发给朋友？直接发 `.html` 文件在微信 / QQ 里往往打不开（聊天工具限制），建议**压缩成 zip 再发**，或托管成网页链接。

## 🎨 制作你自己的贺卡

这张卡由 [interactive-greeting-card-skill](https://github.com/annnguyentt/interactive-greeting-card-skill) 生成器驱动：一张封面图 + 一份 JSON 配置，即可重新生成属于你的贺卡。

### 1. 准备

- Python 3.8+（推荐安装 Pillow，图片会自动转正与压缩）
- 一张封面图（水彩插画 / 照片 / 儿童画都可以）

### 2. 写配置 `card.json`

```jsonc
{
  "title": "圣诞快乐 · 暖冬贺卡",
  "image": "cover.jpg",                 // 封面图
  "shape": "portrait",                  // portrait / square / landscape / original
  "finish": "foil",                     // foil 烫金 / paint 厚涂 / print 印刷
  "foil": {                             // 哪些区域变烫金
    "on": "colour",                     // details 线条 / darks 暗部 / colour 指定色
    "pick": [214, 170, 92],             // 要烫金的颜色（吸取自画面金色）
    "amount": 0.3,
    "border": true                      // 加一圈烫金边框
  },
  "paper": "cream",                     // 内页纸色：white / cream / blush / sage / sky / midnight
  "message": "圣诞快乐！\n愿你这个冬天\n温暖又自在",
  "signature": ["Merry Christmas", "With warm wishes"],
  "effects": {
    "snow":   { "count": 45, "fall": [42, 88] },   // 飘雪：数量与下落速度(px/s)
    "sparkle": { "count": 16 },                    // 烫金闪烁
    "hearts": { "area": [45, 780, 820, 450],       // 礼物冒出的区域（卡片像素坐标）
                "every": [0.5, 1.1] }              // 每次冒出的间隔秒数
  },
  "live": {
    "glows": [                                      // 会发光的光源（坐标同样为卡片像素）
      { "at": [300, 250], "r": 30, "reach": 340, "kind": "flame",  "tap": [300, 250, 80] },
      { "at": [640, 220], "r": 34, "reach": 300, "kind": "breathe", "rays": 7 }
    ]
  }
}
```

### 3. 生成

```bash
python make_card.py card.json -o Christmas-Card.html
```

更多配置项见上游仓库的 `references/options.md`（全部选项）与 `references/living-cards.md`（灯光、移动部件、点击交互）。

### 4. 内页装饰与修改渲染器（本项目额外做的部分）

本项目对上游渲染器做了扩展，如需复用请参考 `renderer/src/` 中的改动：

| 文件 | 改动 |
| --- | --- |
| `faces.js` | 内页双线金边框、雪花、"FROM A WINTER NIGHT / A CHRISTMAS WISH" 标题、拱形插图、NOËL 邮戳、落款花纹；祝福语改为「首行红色大字 + 正文墨绿」的冬夜来信排版；右下角手写署名 |
| `snow.js` | 飘雪粒子由圆块改为**六角雪花**（六臂 + 分叉 + 中心六角，带阴影层） |
| `hearts.js` | "爱心"粒子改为**圣诞礼物盒**（6 种配色的盒身、盖子、丝带、蝴蝶结） |
| `stage.js` | 礼物层改为双面渲染且不做深度测试，翻开后左右两页都会冒礼物；封面动效活跃度在打开状态保持 |
| `live.js` | 礼物尺寸参数调大 |

修改渲染器后重新打包：

```bash
cd renderer
npm install
npm run build   # 产物写入 ../interactive-greeting-card/assets/greeting-card.js
```

> 中文祝福语的手写体：渲染器默认的 Caveat 只有拉丁字符。本项目把祝福语字体子集（仅十几个字，约 20 KB）以 `@font-face` 注入生成的 HTML，与 Caveat 共用字体族名、按 `unicode-range` 分工——英文走 Caveat、中文走书法体，无缝混排。子集化命令：

```bash
python -c "from fontTools import subset; from fontTools.ttLib import TTFont; \
font = TTFont('你的手写字体.ttf'); \
o = subset.Options(); o.flavor = 'woff2'; \
s = subset.Subsetter(options=o); s.populate(text='你要写的字'); s.subset(font); \
font.save('hand.woff2')"
```

## 📁 目录结构

```
├── Christmas-Card.html    # 成品贺卡（双击即开，含全部资源）
├── card.json              # 贺卡配置（本文示例）
├── cover.jpg              # 封面原图
├── screenshots/           # 预览截图
└── renderer/              # 渲染器源码（three.js + 自定义扩展）
    ├── src/
    │   ├── faces.js       # 内页绘制：装饰、冬夜来信排版、署名
    │   ├── snow.js        # 六角雪花粒子
    │   ├── hearts.js      # 礼物盒粒子
    │   ├── stage.js       # 3D 舞台与交互
    │   └── live.js        # 灯光、粒子、点击反应的运动逻辑
    └── build.mjs          # esbuild 打包脚本
```

## 🛠 技术栈

- [three.js](https://threejs.org) 0.185 —— WebGL 渲染、卡片形变（bow）与光照
- 原生 Canvas 2D —— 内页排版绘制与粒子贴图
- [fontTools](https://github.com/fonttools/fonttools) —— 中文字体子集化
- esbuild —— 渲染器打包

## 📄 许可与致谢

本项目基于 [Ann Nguyen](https://x.com/ann_nnng) 的开源项目 [interactive-greeting-card-skill](https://github.com/annnguyentt/interactive-greeting-card-skill)（MIT License）扩展而来，**在此致以感谢**——没有这个出色的生成器，就没有这张贺卡。

- [three.js](https://threejs.org) — MIT License
- [Caveat](https://fonts.google.com/specimen/Caveat)（Impallari Type）— SIL Open Font License
- 内页中文手写字体 "Winter Post Hand" — SIL Open Font License 衍生字体
- 封面插画与祝福语文案版权归作者所有

本项目代码以 [Apache License 2.0](LICENSE) 开源；上游项目与 three.js 的 MIT 许可声明已在 LICENSE 中保留。赠人玫瑰，手有余香——欢迎 Star、Fork 与改进。

---

<p align="center">🎅 Merry Christmas · 愿你这个冬天温暖又自在</p>
