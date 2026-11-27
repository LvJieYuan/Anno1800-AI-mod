# Release 正文模板 / Release notes template

> 用法：Releases → Draft a new release → 选 tag `vX.Y.Z` → 把下面整段复制进去，按本版实际填写。
> 两个版本都按这个结构：**新增 / 变更 / 修复 / 已知限制 / 素材版权 / 贡献 / 安装**。
> 标题格式：`DeepSeekAI X.Y.Z — 一句话亮点`

---

## DeepSeekAI X.Y.Z — 纪元1800 自定义 AI 人物

一句话总结本版做了什么（中文），下一行给英文。

One sentence on what this release changes (English).

### 新增 / Added

- **中文条目**：写清楚加了什么、在哪、有什么实测值
- **English item**: what was added, where, and any measured value

### 变更 / Changed

- 参数、目录结构、文档上的改动（没有就删掉这一节）

### 修复 / Fixed

- **中文**：现象 → 原因 → 处理方式
- **English**: symptom → cause → fix

### 已知限制 / Known limitations

| 项 Item | 说明 Detail |
|---|---|
| 手指 Fingers | 模型自带 12 根手指骨权重为 0，现用两根替代骨只能整体弯曲，做不出「比耶」 |
| 语音 Voice | 原版语音是 Wwise Vorbis `.wem`；自制 PCM `.wem` 会让游戏在加载阶段崩溃，故不含自定义语音 |
| 表情 Expressions | 仅眨眼；撒娇 / 生气需要另做「小块 + 骨骼位移显隐」 |
| 袖子 Sleeves | 材质 `_19` 在宽大处仍会随上臂外扩 |

> 这四条是模型固有约束，除非本版解决了其中一项，否则原样保留并注明「本版已解决：xxx」。

### 素材版权（重要）/ Credits

3D 模型来自公益的 MMD 模型，原作者署名 **Mzkagami（水原猫）**，原作者版权卡写明「仅供个人娱乐、禁止商用」。本 mod 仅限个人娱乐使用，**禁止任何商业用途**；二次分发请保留 `LICENSE.txt` 与原作者署名。详见仓库内 `LICENSE.txt`。

The 3D model is a free MMD model by **Mzkagami (水原猫)** — personal entertainment only, commercial use prohibited. Keep `LICENSE.txt` and the original credit when redistributing.

### 接手 / 贡献 / Contributing

先读 `文件索引.txt` → `BUILD.txt` → `CONTRIBUTING.txt`；每个文件都有一份中英双语 `<文件名>.txt` 注释。

### 安装 / Install

解压 `DeepSeekAI X.Y.Z.rar`，把 `DeepSeekAI X.Y.Z` 文件夹整体放进 `Anno 1800\mods\`；启动后对手选择界面出现「自定义AI大肥鱼 / Bubbles」。

Extract and drop `DeepSeekAI X.Y.Z` into `Anno 1800\mods\`.
