# 奶龙扫雷 · Nailong Minesweeper

把经典扫雷做成一整套**奶龙主题**的本地网页游戏 —— 纯静态、零依赖、断网可玩，双击 `index.html` 就开始。

![封面](screenshots/1-cover.png)

---

## 特性

**皮肤**
- 未翻开 = 奶油砖，已翻开 = 奶白格
- 旗子 = 奶蛋脸（黄），地雷 = 同款脸（红）
- 中间的重置键有三种表情：平常是侧脸奶蛙，踩雷变张口奶蛙，通关变戴红冠的鸡
- 数字沿用经典彩色徽章，不打断肌肉记忆

**玩法（传统扫雷规则）**
- 第一次点击一定不是雷，并自动展开一片空白
- 左键翻格 / 右键插旗 / 点数字和弦（旗数对上就展开周围）
- 五档难度：初级 9×9、中级 16×16、专家 30×16、**满屏**（按窗口自适应）、自定义
- 计时、剩余雷数、本机最佳成绩

**声音**
- 翻格：`我是奶龙` ↔ `我才是奶龙` 交替
- 插旗：`你是奶龙` ↔ `你才是奶龙` 交替
- 和弦成功：`咦～`
- 踩雷 / 通关：与全屏结算图同进同出

![对局](screenshots/2-game.png)

**结算**
- 通关：全屏天使奶蛙 + 20 秒配乐
- 踩雷：全屏捧腹大笑 + 14.8 秒笑声
- 都是点一下关闭，画面和声音一起收

| 通关 | 踩雷 |
|---|---|
| ![](screenshots/3-win.png) | ![](screenshots/4-lose.png) |

---

## 快速开始

1. 下载/克隆本仓库
2. **双击 `index.html`**（推荐 Edge / Chrome）
3. 点一下封面开始

> 第一次点击之后才会有声音 —— 浏览器不允许页面自动播放音频。

也可以把它丢到任意静态服务器上，比如：

```bash
python -m http.server 8000
# 打开 http://localhost:8000
```

---

## 玩法

| 操作 | 效果 |
|---|---|
| 左键点未翻开格 | 翻开 |
| 右键点未翻开格 | 插旗 / 取消旗子 |
| 左键点已翻开的数字 | 若周围旗数 == 数字，翻开其余格子（和弦） |
| 点顶部表情键 | 重开一局 |
| 按 `R` | 重开一局 |

数字表示周围 8 格的雷数。开局第一下必安全。

---

## 目录结构

```
.
├── index.html          # 主文件（样式 + 皮肤映射 + 音效 + 封面/结算）
├── game.js             # 游戏逻辑（在原版基础上补了和弦 / 提高格子上限）
├── twemoji.js          # emoji → 图片（数字徽章用）
├── twemoji/72x72/      # 29 张数字与小图标
├── art/                # 皮肤素材（格子/旗子/雷/表情键/封面/结算图）
├── sfx/                # 通关音乐、踩雷笑声（外部引用）
├── screenshots/        # README 用的截图
├── icon-192.png        # PWA 图标
├── manifest.json       # PWA 清单（可选，不装也能玩）
└── sw.js               # Service Worker（可选，file:// 下自动跳过）
```

---

## 技术说明

整个项目是**在原版 emoji-minesweeper 上做"贴图替换 + 逻辑补丁"**，没有重写引擎：

**1. 皮肤怎么换的**

原版把 4 个槽位（空 / 雷 / 旗 / 未翻开）和 9 个数字交给 `twemoji.parse()` 转成图片。这里在 `twemoji.js` 之后劫持了一个映射表：

```js
twemoji.parse = function (input, options) {
  var src = ART[input];                       // 🍚💥🐣🥚 → art/*.png
  if (src) return '<img class="emoji" src="' + src + '">';
  return parse.call(twemoji, input, options); // 数字等照旧
};
```

所以数字保持原样，只换掉棋盘元素，游戏逻辑一行没动。

**2. 给 `game.js` 打的两个补丁**
- 补上真正的**和弦**（点已翻开的数字，旗数对上才展开；原来只有个"双击无脑展开"的危险实现）
- 把原版写死的 **2500 格上限**提到 8000，否则"满屏"在 2K 屏上会直接弹窗拒绝开局

**3. 满屏模式**
切到满屏时给 `<body>` 加 `dense` 类，格子从 30px 缩到 25px，再按窗口尺寸算行列：

```js
cols = floor((innerWidth  - 24) / 25)
rows = floor((innerHeight - 190) / 25)
```

**4. 音频**
短语音（4 段，共约 240KB）用 base64 内联进 HTML，走 Web Audio 的 `decodeAudioData`，每次播放新建 `BufferSource`，所以**连点可以叠加**；长音乐（通关 20s / 踩雷 14.8s）放外部 `sfx/*.wav`，避免 HTML 膨胀。

---

## 授权（重要）

本项目分为两部分，授权不同：

**① 引擎部分 —— MIT**
`game.js`、`twemoji.js` 以及 `index.html` 中来自原项目的代码，来自 [muan/emoji-minesweeper](https://github.com/muan/emoji-minesweeper)（MIT）。
按 MIT 协议，这部分**必须保留原始版权声明**，详见 [LICENSE-MIT-upstream.txt](LICENSE-MIT-upstream.txt)。

**② 本项目新增部分 —— 保留所有权利**

包括但不限于：`art/`（皮肤素材、封面、结算图）、`sfx/`、`screenshots/`、`README.md`，以及 `index.html` 中的皮肤映射、音效系统、封面与结算层代码。

- ✅ **允许**：个人学习、研究、在自己的设备上运行和修改
- ❌ **禁止商用**：任何商业用途（含投放广告、付费分发、商业演示、付费课程/直播、打包进商业产品等）**必须事先取得作者书面授权**
- ❌ 禁止移除或修改本授权声明
- 📩 二次分发请保留本文件并注明出处；商业授权请联系作者

**③ 第三方内容提示**

- **奶龙**角色形象及相关二创图片的版权归原权利方所有，不在本项目的授权范围内
- 音频素材来自公开平台（B 站视频 / 爱给网），仅作个人娱乐用途
- 数字图标来自 [Twemoji](https://github.com/jdecked/twemoji)（CC-BY 4.0）

> 如果你要把它公开分发或商用，请先自行替换掉这些第三方素材，或取得相应授权。

---

## 致谢

- [muan/emoji-minesweeper](https://github.com/muan/emoji-minesweeper) —— 原版引擎与交互设计（MIT）
- [Twemoji](https://github.com/jdecked/twemoji) —— 数字与表情图标（CC-BY 4.0）
- 奶龙 —— 角色形象版权归原权利方

---

<p align="center">仅供学习与娱乐 · 不可商用 · 商用需授权</p>
