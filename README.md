# 无限暖暖 · 星愿圣诞树

用《无限暖暖》里四种道具的真实图标堆成的四棵会发光的圣诞树：

- **奇想星**
- **启示水晶**
- **钻石**
- **银星石**（无垠星石 / Stellarite）

**在线预览：<https://133lxxxxx.github.io/nikki-christmas-trees/>**

![预览](preview.png)

## 玩法

- **点击任意一棵圣诞树**：单独放大查看，放大后动画继续播放；点 `✕`、点空白处或按 `Esc` 关闭。
- **右下角音乐按钮**：开关背景音乐（《\\\Nikki Nikki///》— 无限暖暖 / FoldEcho）。
  - 浏览器一般不允许自动出声，所以音频被拦截时，页面上的第一次点击/按键会自动开始播放。
- 鼠标移到树上，树会跟着轻轻偏头。

![放大查看](preview-modal.png)

## 说明

- `index.html` 是线上使用的轻量版：图标和音乐从同目录的 `assets/` 读取，HTML 只有约 40 KB，手机打开更快。
- `standalone.html` 是单文件版：图标和音乐都以 base64 内嵌（约 5 MB），可以单独发给别人、离线双击打开。
- `preview.png`、`preview-modal.png` 是页面效果截图。
- `assets/` 里是素材（图标 PNG 与 `bgm.mp3`），方便替换。
- 页面用 Canvas 2D 绘制，无外部依赖、无构建步骤。
- 树的高度由 Canvas 画布自身比例撑开，不依赖 CSS `aspect-ratio`，老一些的手机浏览器 / 微信内置浏览器也能正常显示。

## 素材来源

- 道具图标：Infinity Nikki Wiki (Fandom)
  - [Whimstar (Wishfield) Icon](https://infinity-nikki.fandom.com/wiki/File:Whimstar_(Wishfield)_Icon.png)
  - [Revelation Crystal Icon](https://infinity-nikki.fandom.com/wiki/File:Revelation_Crystal_Icon.png)
  - [Diamond Icon](https://infinity-nikki.fandom.com/wiki/File:Diamond_Icon.png)
  - [Stellarite Icon](https://infinity-nikki.fandom.com/wiki/File:Stellarite_Icon.png)
- 背景音乐：网易云音乐 [《\\\Nikki Nikki///》— 无限暖暖 / FoldEcho](https://music.163.com/song?id=2667994750&userid=1523286185)。

> 以上游戏素材和音乐的版权归其原作者 / 发行方所有，此页面仅作个人欣赏与非商业展示。
