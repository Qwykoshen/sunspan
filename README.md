# 巡日桥 · Sunspan

[原版在线试玩](https://n0tanti.github.io/sunspan/) · [本地运行](#本地运行) · [操作方式](#操作方式) · [源码导览](#源码导览)

盐峡对岸的日塔还没亮，通往它的桥也只修了一半。作为巡桥员，你要转动手轮，让桥面从脚下伸出，再借一道日光唤醒沉在水里的石阶。

《巡日桥》是一款用 JavaScript 和 Canvas 2D 制作的横版机关解谜游戏。画面与音乐都由浏览器实时生成，整个游戏可以打包成一个离线可玩的 HTML 文件。

![《巡日桥》实机画面：盐峡天文台、半圆日扇与水面倒影](./assets/cover.jpg)

## 操作方式

| 动作 | 键盘 |
| --- | --- |
| 向左、向右移动 | `A` / `D` 或 `←` / `→` |
| 跳跃 | `Space`、`W` 或 `↑` |
| 转动手轮、调整日镜 | 靠近机关后按 `E` |
| 从头开始 | `R` |

触屏设备可使用画面下方的方向、跳跃和操作按钮。右上角的 **开启声音** 可以打开配乐和音效。想先看看路线，选择 **看演示**；点 **开始试玩** 即可切回手动操作。

<details>
<summary>卡在半路？展开查看过桥提示</summary>

1. **升桥**：走到第一只手轮旁按 `E`，等桥面伸到对岸再出发。日扇升起时，桥还在伸长。
2. **调镜**：在第二只手轮旁按 `E`，观察光束落点。再转一次，让光束照中对岸的金色圆盘。
3. **登塔**：等石阶升起，向右助跑，靠近平台边缘时起跳，连续越过两处断口。

落水后会回到最近的存档点，已经启动的机关会保留进度。

</details>

## 本地运行

准备好 **Python 3** 和现代浏览器即可。默认构建只用 Python 标准库，无需安装 npm 依赖或启动服务器。

在仓库根目录（包含 `src` 和 `assets` 的目录）执行：

**macOS**

```bash
python3 src/build.py && open ../output/sunspan/sunspan.html
```

**Windows（PowerShell）**

```powershell
py -3 src/build.py
Start-Process ..\output\sunspan\sunspan.html
```

**Linux**

```bash
python3 src/build.py && xdg-open ../output/sunspan/sunspan.html
```

构建脚本会打印生成文件的完整路径。**`output` 与仓库文件夹并列**，不在仓库内部。以仓库名 `sunspan` 为例：

```text
工作目录/
├── sunspan/                  # 仓库根目录，在这里执行构建命令
│   ├── assets/
│   ├── src/
│   └── README.md
└── output/
    └── sunspan/
        └── sunspan.html      # 双击即可离线游玩
```

修改源码后，重新构建并刷新页面即可。要在另一台电脑上游玩，只需复制生成的 `sunspan.html`，不需要再安装 Python。

## 画面、动作与声音

- **从盐湾到日塔**：沿途天光从蓝紫色渐变为杏金色。水面映出同一帧里的桥、人物和机关，再由波纹扰动倒影。
- **会伸长的路**：桥面实际伸出多少，角色就能走多远。关卡每秒更新 60 次，自动演示也遵循与手动操作相同的移动、碰撞和落水规则。
- **听得见的落脚点**：浏览器实时合成拨弦与木管声部。脚掌触地时，石岸、桥面和升降石阶会发出不同的脚步声。

## 源码导览

| 想了解的部分 | 从这里开始 |
| --- | --- |
| 页面与单文件打包 | [page.html](./src/page.html) · [build.py](./src/build.py) |
| 关卡、操作与演示 | [level.js](./src/level.js) · [play.js](./src/play.js) · [showcase.js](./src/showcase.js) |
| 角色步态与绘制 | [motion.js](./src/motion.js) · [courier.js](./src/courier.js) |
| 机关、天光与水面 | [machines.js](./src/machines.js) · [daylight.js](./src/daylight.js) · [estuary.js](./src/estuary.js) |
| 配乐与音效 | [score.js](./src/score.js) · [sound.js](./src/sound.js) |

## 原作与署名

《巡日桥 · Sunspan》原作：阿提（ANTi） · [作品档案](https://note.archein.site/) · [原版试玩](https://n0tanti.github.io/sunspan/)
