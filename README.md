# 善良大肥鱼 · 自定义 AI 人物 / Good Fatty — Custom AI for Anno 1800

[![Release](https://img.shields.io/github/v/release/LvJieYuan/Anno1800-AI-mod?label=release&color=brightgreen)](https://github.com/LvJieYuan/Anno1800-AI-mod/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/LvJieYuan/Anno1800-AI-mod/total?label=downloads)](https://github.com/LvJieYuan/Anno1800-AI-mod/releases)
[![License](https://img.shields.io/badge/license-%E4%B8%AA%E4%BA%BA%E5%A8%B1%E4%B9%90%20%C2%B7%20%E7%A6%81%E6%AD%A2%E5%95%86%E7%94%A8-red)](LICENSE.txt)
[![Anno 1800](https://img.shields.io/badge/game-Anno%201800-blue)](https://www.anno-union.com/)

**简体中文** · [English](#english)

> 给《纪元 1800》加一位自定义 AI 对手「善良大肥鱼」：3D 立绘会眨眼、会做 6 套动作，AI 强弱有 **162 项参数**可以自己调。

[![Download latest](https://img.shields.io/badge/⬇_DOWNLOAD-1.0.1-success?style=for-the-badge)](https://github.com/LvJieYuan/Anno1800-AI-mod/releases/latest)
[![Changelog](https://img.shields.io/badge/CHANGELOG-1.0.1-informational?style=for-the-badge)](https://github.com/LvJieYuan/Anno1800-AI-mod/releases)

[安装](#安装) · [版本](#版本) · [AI 参数](#ai-强弱参数) · [已知限制](#已知限制) · [文档](#文档地图) · [版权](#版权重要)

---

## 版本

| 版本 | 日期 | 重点 |
|---|---|---|
| **1.0.1** | 2026-11-27 | 新增 162 项 AI 强弱参数（照抄原版 GUID 85 Lady Margaret Hunt）、`AI参数清单.txt`、`CHANGELOG.txt`；修复 `assets.xml` 注释里的 `----` 导致 XML 非法 |
| 1.0.0 | 2026-11-27 | 目录按 New Horizons 结构重排（`[Component] Main` → `[Component] AI`）；每个文件配中英双语 `.txt` 注释；补 `LICENSE` / `CONTRIBUTING` / `BUILD` / `文件索引` |
| 0.1.0 | 2026-11-26 | 首个可加载版本：自定义 AI + 3D 肖像 + 6 个动作 + 眨眼 |

## 安装

1. 到 [Releases](https://github.com/LvJieYuan/Anno1800-AI-mod/releases) 下载最新的 `DeepSeekAI X.Y.Z.rar`
2. 解压，把里面的 `DeepSeekAI X.Y.Z` 文件夹**整体**放进 `Anno 1800\mods\`
   - 正确结构：`mods\DeepSeekAI X.Y.Z\[Component] AI`、`[Component] Portrait`、`[Component] UI`
3. 启动游戏，对手选择界面会出现「自定义AI大肥鱼 / Bubbles」
4. 验证：`%USERPROFILE%\Documents\Anno 1800\log\mod-loader.log` 末尾应出现四行 `Load` + `Loading complete`

> 修改游戏文件有风险，先备份存档。

## AI 强弱参数

1.0.1 把原版最强 AI（GUID 85 **Lady Margaret Hunt**，同一 Hard 模板）的 `ConstructionAI`（62 项）与 `MilitaryAI`（100 项）完整写入本 mod 的资产 `2180001`，数值照抄未改动。

关键实测值：占二岛延迟 `1,200,000 ms`、造船 `TimeBonus/ProductBonus 0.6`、攻击间隔 `600,000 ms`、兵力阈值 `100`。

<details>
<summary><b>点击展开：想让 AI 更强 / 更弱，改哪个数字</b></summary>

<br>

| 想要的效果 | 改哪里 | 方向 |
|---|---|---|
| 建设更慢（更弱） | `ShipConstructionBonus` 的 `TimeBonus` / `ProductBonus` | 调大，如 `1.0` = 明显变慢 |
| 造船更快（更强） | 同上 | 调小 |
| 少进攻 | `MilitaryAI/Attack/AttackInterval` | 调大（当前 `600000` ms，即 10 分钟评估一次） |
| 更爱扩张 | `ConstructionAI/IslandSettlement/Settle2ndIslandDelay` | 调小（当前 `1200000` ms = 20 分钟） |

完整 162 项逐条清单见压缩包内 `AI参数清单.txt`（中英双语，含路径、当前值、调法）。

注意：数值均为整数毫秒或比例（`0~1` / `0~100`），写成小数或负数可能被引擎忽略。

</details>

## 已知限制

| 项 | 说明 |
|---|---|
| 手指 | 模型自带 12 根手指骨权重为 0，现用两根替代骨只能整体弯曲，做不出「比耶」 |
| 语音 | 原版语音是 Wwise Vorbis `.wem`；自制 PCM `.wem` 会让游戏在加载阶段崩溃，故本版不含自定义语音 |
| 表情 | 仅眨眼；撒娇 / 生气需要另做「小块 + 骨骼位移显隐」 |
| 袖子 | 材质 `_19` 在宽大处仍会随上臂外扩 |

<details>
<summary><b>点击展开：技术实测数据</b></summary>

<br>

```text
材质 36 个 / 动画槽 6 个 / 序列 9 条 / 贴图 432 张 BC7
顶点 ~46.7k / 骨骼 82 / 站立基准 Center.y + Position.y = 2.85
眨眼：第 96、192 帧（眼球压扁 0.58 + 后缩 0.012）
手臂权重：单转右大臂只影响右侧 2,356 顶点，左侧 0
```

</details>

## 文档地图

压缩包内每份文档都是中英双语，且每个文件都配一份 `<文件名>.txt` 注释。

| 文件 | 作用 |
|---|---|
| `文件索引.txt` | 每个文件是干什么的 —— **先读这个** |
| `BUILD.txt` | 怎么重新生成 rdm / 贴图 / cfg |
| `CONTRIBUTING.txt` | 已知问题与待办（手指、语音、表情） |
| `LICENSE.txt` | 素材来源与许可（模型禁止商用） |
| `CHANGELOG.txt` | 0.1.0 / 1.0.0 / 1.0.1 变更记录 |
| `AI参数清单.txt` | 162 项 AI 参数的路径、当前值、调法 |
| `开发日志.txt` | 完整开发过程（时间轴 + 技术章节） |

接手 / 贡献顺序：`文件索引.txt` → `BUILD.txt` → `CONTRIBUTING.txt`。

## 版权（重要）

3D 模型来自公益 MMD 模型「蓝色大肥鱼」，原作者 **Mzkagami（水原猫）**，版权卡原文写明「仅供个人娱乐、禁止商用」。

- 本 mod **仅限个人娱乐使用**，禁止任何商业用途
- 二次分发请保留 `LICENSE.txt` 与原作者署名
- 代码 / 配置（`assets.xml`、`cfg`、`ifo`、构建脚本、文档）可读取、修改、再发布，同样仅限非商业

详见 [LICENSE.txt](LICENSE.txt)。

---

<a id="english"></a>

## English

A custom AI opponent for **Anno 1800** — *Good Fatty (Bubbles)*.

> A 3D portrait that blinks and plays six clips, plus **162 tunable AI parameters** so you can make her as aggressive or as lazy as you like.

[![Download latest](https://img.shields.io/badge/⬇_DOWNLOAD-1.0.1-success?style=for-the-badge)](https://github.com/LvJieYuan/Anno1800-AI-mod/releases/latest)

### Install

1. Download `DeepSeekAI X.Y.Z.rar` from [Releases](https://github.com/LvJieYuan/Anno1800-AI-mod/releases).
2. Extract and drop the whole `DeepSeekAI X.Y.Z` folder into `Anno 1800\mods\`.
3. Launch the game; **Bubbles** appears in the opponent selection.
4. Check `Documents\Anno 1800\log\mod-loader.log` — it should end with four `Load` lines and `Loading complete`.

> Back up your saves before modding.

<details>
<summary><b>Click to expand: what can be tuned</b></summary>

<br>

1.0.1 ships the complete `ConstructionAI` (62 parameters) and `MilitaryAI` (100 parameters) blocks of the strongest vanilla AI — **GUID 85 Lady Margaret Hunt**, same Hard template — copied unchanged into asset `2180001`.

Benchmarks: second-island delay `1,200,000 ms`, shipbuilding `TimeBonus/ProductBonus 0.6`, attack interval `600,000 ms`, force threshold `100`.

| Goal | Where | Direction |
|---|---|---|
| Weaker AI | `ShipConstructionBonus` → `TimeBonus` / `ProductBonus` | increase (e.g. `1.0` = much slower) |
| Fewer attacks | `MilitaryAI/Attack/AttackInterval` | increase (currently `600000` ms) |
| Faster expansion | `ConstructionAI/IslandSettlement/Settle2ndIslandDelay` | decrease (currently `1200000` ms) |

The full 162-entry list (path, current value, tuning hint, bilingual) is `AI参数清单.txt` inside the archive.

</details>

### Known limitations

| Item | Detail |
|---|---|
| Fingers | The model's 12 finger bones carry zero weight; the two replacement bones only curl the whole hand, so no "V sign" |
| Voice | Vanilla voice is Wwise Vorbis `.wem`; a PCM `.wem` crashes the game while loading, so this build has no custom voice |
| Expressions | Blink only; cute / angry faces need small patches toggled by bone translation |
| Sleeves | Material `_19` still flares with the upper arm in wide poses |

### Docs (bilingual)

`文件索引.txt` (file index, read first) → `BUILD.txt` (rebuild pipeline) → `CONTRIBUTING.txt` (known issues & TODO) · `CHANGELOG.txt` (0.1.0 / 1.0.0 / 1.0.1) · `AI参数清单.txt` (162 parameters) · `LICENSE.txt` · `开发日志.txt`

### License

The 3D model is a free MMD model by **Mzkagami (水原猫)** — *personal entertainment only, commercial use prohibited*. This mod is non-commercial; keep `LICENSE.txt` and the original credit when redistributing. See [LICENSE.txt](LICENSE.txt).

---

[⬆ 回到中文](#善良大肥鱼--自定义-ai-人物--good-fatty--custom-ai-for-anno-1800)
