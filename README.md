<p align="center">
  <img src="docs/assets/cover.jpg" alt="叶片测量" width="720">
</p>

<div align="center">

# leaf-measure

**简体中文** · [English](./README.en.md)

<a id="中文"></a>

<a id="chinese"></a>

用 Fiji 和 FAMeLeS 批量测量叶片面积、周长、长宽和形状。可以在 Codex、Claude Code 中调用，也可以用 Python CLI 复现同一流程。

[快速开始](#快速开始) · [两种分析模式](#两种分析模式) · [输出内容](#输出内容) · [手动安装](#手动安装)

</div>

测量结果默认使用像素单位。先对照轮廓图确认叶片被正确分开，再核对 `results.csv` 的记录。转换到实际长度和面积前，请确认图像比例尺。

## 快速开始

先用一个只含少量叶片图像的文件夹试跑。首次安装可能下载 Fiji 和公开资源，后续运行会自动检查更新。

### 给 Agent 用户

如果你平时就是对 Codex / Claude Code 说一句话来完成安装和分析，这个仓库应该这样用：

#### 最快路径：从 GitHub 安装 Skill

1. 让 agent 的 skill installer 直接安装：
   - repo: `Rimagination/leaf-measure`
   - path: `skills/leaf-measure`
2. 安装后重启 Codex，或刷新技能列表
3. 然后对 agent 说：

```text
请用 leaf-measure 分析这个文件夹。若我尚未选择 Full image 或 Thumbnails，请先解释差别并让我选择。
然后列出面积、周长、长度、宽度、圆形度和实体度。
```

这条路径已经做过真实验证：
- skill 会安装到 `$CODEX_HOME/skills/leaf-measure`
- 首次运行时会把共享仓库拉到 `$CODEX_HOME/vendor/leaf-measure`
- 后续运行默认会先刷新共享仓库，并把已安装 skill 同步到最新 canonical 内容
- 然后自动 bootstrap 并输出 `results.csv`

**核对结果**时，检查目标叶片有没有被合并或漏掉，再决定是否处理整批图像。

## 两种分析模式

- `Full image`
  - 保留整张原图
  - 对图中所有叶片做测量
  - 输出整图的二值分割图和轮廓图
- `Thumbnails`
  - 除了测量结果，还会把每片叶子单独导出
  - 适合后续逐叶检查或构建单叶数据集

直观例子：

- `Full image`：一张图里有 5 片叶子，输出结果表里有这 5 片叶子的 5 行记录，同时输出该整张图的二值图和轮廓图
- `Thumbnails`：同样是 5 行记录，但还会额外导出 5 张单独叶片裁切图，以及对应的单叶二值图和轮廓图

### 能测什么

对每个检测到的叶对象，输出：

- 面积 `Area`
- 周长 `Perim.`
- 长度 `Length`
- 宽度 `Width`
- 圆形度 `Circ.`
- 实体度 `Solidity`

默认单位是像素。若图像中存在 DPI 元数据，程序会记录并提示如何换算，但不会自动改成物理单位。

## 输出内容

每次运行都会生成：

- `results.csv`
- `results_fameles_particles_raw.csv`（需要保留原始粒子级测量时）
- `manifest.json`
- `run_summary.md`
- `method_summary.md`
- `trait_explanations.md`

模式相关输出：

- `full`
  - `01b_bandpass/`
  - `01c_contrasted/`
  - `02_area/`
  - `03_outline/`
- `thumbnails`
  - `01a_bandpass/`
  - `01b_contrasted/`
  - `02_thumbnails/`
  - `03_area/`
  - `04_outline/`

在 `Thumbnails` 模式下，`leaf-measure` 默认把 `results.csv` 整理成“一张导出的单叶图一行”。如果原始 FAMeLeS 第二步测量在某些单叶图中检测到了多个粒子，原始粒子级结果会保留在 `results_fameles_particles_raw.csv`，方便追溯。

## 已知限制

- 默认输出仍是像素单位
- 分割质量仍受图像质量、背景和对比度影响
- `PyImageJ interactive` 有平台依赖：
  - macOS 需要图形会话
  - Linux 服务器或容器通常需要 `Xvfb`
- `Thumbnails` 依赖 legacy ImageJ 行为，部署前应在目标环境验证

### 自动修复说明

`leaf-measure` 默认优先保留原始 FAMeLeS 计算路径，尤其是在未命中伪影判据的正常图像上。

- `Full image`：如果二值图出现“边缘连通背景包住叶片”的失真形态，程序会先移除该背景伪影，再重新测量
- `Thumbnails`：会先做一个轻量预判，检查输入图像是否存在明显的暗色边缘伪影；命中时直接走更稳的修复路径，未命中时继续走原始 FAMeLeS 宏路径
- 对未命中该判据的图像，`Thumbnails` 不会先跑额外的整图探测流程，因此正常样本更快，也不会静默改写默认行为

运行完成后，请查看：

- `run_summary.md`：是否触发了自动修复
- `method_summary.md`：本次运行走的是原始路径还是修复路径
- 二值图和轮廓图：用于快速复核自动分割是否合理

### 当前执行策略

基线执行器是 Fiji 的 `-batch` 模式直接调用。

- `Full image`：已作为基线路径支持
- `Thumbnails`：当前也可运行，但仍应在目标环境上验证显示相关行为
- `PyImageJ interactive`：保留为可选增强路径，不是默认执行器
- `PyImageJ headless`：不是本项目的默认支持路径

## 进阶使用与验证

### 这是什么

`leaf-measure` 面向这样一句话请求：

`请测量这个文件夹中叶片的面积、周长、长度、宽度、圆形度和实体度。`

它保留论文方法的科学核心不变：

- 原始 FAMeLeS 宏仍然是方法核心
- Fiji 仍然是执行引擎
- 共享 Python CLI 把流程变成稳定接口
- 轻量 Skill 让 Codex / Claude Code 可以直接调用

<details>
<summary>仓库结构与本地技能目录</summary>

共享 Python 引擎和 Skill 源文件位于此仓库。`bootstrap` 或 `sync-skills` 会在本地生成 `.agents/` 和 `.claude/` 下的技能目录。

</details>

当前发布说明见 [docs/releases/v0.1.0.md](docs/releases/v0.1.0.md)。

### 最快路径：直接打开仓库

如果你已经打开了这个仓库作为工作区，最短路径是先让 agent 跑：

```text
运行 .\scripts\bootstrap.ps1 安装 Python 依赖，按需获取 Fiji 和公开的 Figshare 资源，并写出机器可读的环境检查报告。
```

1. 让 agent 打开这个仓库作为工作区
2. 对 agent 说：

```text
配置这个项目并检测 Fiji。若我尚未选择分析模式，先说明 Full image 和 Thumbnails 的区别，再测量文件夹中的叶片。
```

或者更具体一点：

```text
请用 leaf-measure 分析这个文件夹。若我尚未选择 Full image 或 Thumbnails，请先解释差别并让我选择。
然后列出面积、周长、长度、宽度、圆形度和实体度。
```

仓库已经给 agent 准备好了：

- 共享 CLI：`python -m engine.cli analyze ...`
- canonical skill 源：`skills/leaf-measure/`
- 本地生成的 repo-local skills：
  - `.agents/skills/leaf-measure/`
  - `.claude/skills/leaf-measure/`
- 运行时模板：`config/runtime.example.toml`
- 自动 bootstrap 脚本：`scripts/bootstrap.ps1`
- 上游资源 staging 脚本：`scripts/stage-assets.ps1`
- skill 同步脚本：`scripts/sync-skills.ps1`

如果你不想每次都先打开整个仓库，也可以把 canonical skill 单独安装到全局技能目录：

```powershell
python -m engine.cli install-skill
```

默认会安装到 `$CODEX_HOME/skills/leaf-measure`（未设置 `CODEX_HOME` 时为 `~/.codex/skills/leaf-measure`）。
安装后，skill 自带的 `scripts/setup_and_analyze.py` 会在分析前先更新共享仓库缓存，并把当前已安装 skill 同步到仓库里的 canonical `skills/leaf-measure/`，然后自动执行 `doctor` 和 `bootstrap`。
如果你打开的是仓库本身，`.\scripts\bootstrap.ps1` 也会自动把 canonical `skills/` 同步到本地 `.agents/` 和 `.claude/`。

如果你想显式刷新已安装 skill，而不是等到下一次分析时自动同步，可以运行：

```powershell
python scripts/setup_and_analyze.py self-update
```

如果你当前就在仓库里，也可以直接刷新全局安装副本：

```powershell
python -m engine.cli update-skill
```

如果你想直接从 GitHub 安装这个独立 skill，而不是先 clone 整个仓库，请让 agent 的 skill installer 安装：

- repo: `Rimagination/leaf-measure`
- path: `skills/leaf-measure`

安装完成后，重启 Codex 或重新加载技能列表，让新安装的 `leaf-measure` skill 被发现。

也就是说，对 agent 用户来说，重点不是“先看 pip 怎么装”，而是：

- 仓库能不能被 agent 直接理解
- skill 能不能被发现
- 运行时能不能自动探测
- 结果是不是结构化输出

推荐先让 agent 直接运行：

```text
运行 .\scripts\bootstrap.ps1 安装 Python 依赖，按需获取 Fiji 和公开的 Figshare 资源，并写出机器可读的环境检查报告。
```

如果你只想补齐其中一项，也可以继续让 agent 做下面这些事：

```text
在本机查找 fiji-windows-x64.exe，使用找到的 Fiji 路径运行 leaf-measure。
```

最直接的覆盖方式是给 CLI 显式传入：

```powershell
python -m engine.cli analyze --input "<folder>" --output "<run-dir>" --mode full --fiji "D:\path\to\Fiji"
```

如果只缺上游宏和试验包，先让 agent 做这件事：

```text
执行 python -m engine.cli fetch-assets，然后使用该资源路径运行 leaf-measure。
```

对应命令：

```powershell
python -m engine.cli fetch-assets
python -m engine.cli analyze --input "<folder>" --output "<run-dir>" --mode full --assets ".\.leaf-measure-assets"
```

如果你已经把 canonical skill 安装到了全局目录，也可以直接在已安装 skill 目录中让 agent 调这个 helper：

```text
在已安装的 leaf-measure 技能目录下执行
python scripts/setup_and_analyze.py analyze --input "<folder>" --output "<run-dir>" --mode full
```

### 手动安装

如果你想手动安装或排查环境，再看这一节。

#### 1. 克隆仓库

```powershell
git clone https://github.com/Rimagination/leaf-measure.git leaf-measure
cd leaf-measure
```

如果你还在本地开发阶段，没有公开仓库地址，也可以直接在现有目录中使用：

```powershell
cd D:\path\to\leaf-measure
```

#### 2. 最简单的安装方式

```powershell
.\scripts\bootstrap.ps1
```

它会：

- 在当前 Python 环境中安装 `leaf-measure`
- 如果本地缺少 Fiji，就从官方地址下载
- 如果本地缺少上游宏和 `Trial.zip`，就从论文指向的 Figshare 资源页拉取并 stage 到 `.leaf-measure-assets/`
- 在 `config/doctor.json` 中写出 machine-readable 的运行环境报告

#### 3. 手动创建 Python 环境并安装依赖

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -U pip
python -m pip install -e .[dev]
```

#### 4. 手动准备 Fiji

你需要本地 Fiji 安装。推荐做法：

- 直接把 Fiji 放到仓库旁边或仓库内，便于自动发现
- 或者在 `config/runtime.toml` / `FIJI_DIR` 中显式指定路径

你也可以单独自动下载：

```powershell
python -m engine.cli fetch-fiji
```

#### 5. 生成本地运行时配置

```powershell
Copy-Item config\runtime.example.toml config\runtime.toml
```

或：

```powershell
.\scripts\bootstrap.ps1
```

或单独写出诊断报告：

```powershell
python -m engine.cli doctor --output config\doctor.json
```

#### 6. 如果只想单独准备上游资源

```powershell
python -m engine.cli fetch-assets
```

如果你已经手动下载并解压了上游包，也可以继续使用本地 staging：

```powershell
.\scripts\stage-assets.ps1 -SourceRoot "<downloaded-or-extracted-upstream-package>"
```

### 手动运行

#### 1. 环境要求

- Python 3.11+
- 本地 Fiji 安装
- 当前仓库已验证的平台是 Windows

#### 2. 配置运行时

运行时路径按以下优先级解析：

1. CLI 参数
2. `config/runtime.toml`
3. 环境变量，如 `FIJI_DIR`
4. 仓库附近的常见安装路径自动发现

复制模板：

```powershell
Copy-Item config\runtime.example.toml config\runtime.toml
```

或直接运行：

```powershell
.\scripts\bootstrap.ps1
```

#### 3. 执行分析

`Full image`：

```powershell
python -m engine.cli analyze --input "D:\path\to\images" --output "D:\path\to\run-full" --mode full
```

`Thumbnails`：

```powershell
python -m engine.cli analyze --input "D:\path\to\images" --output "D:\path\to\run-thumbnails" --mode thumbnails
```

### 为什么可信

仓库包含：

- 自动回归测试：`tests/`
- 外部 assets 目录中的参考输入与 golden 输出

说明：

- 本仓库已经采用 Option B
- 上游宏、试验输入和 golden 输出默认不再随公开仓库分发
- 本地验证请使用 `.leaf-measure-assets/` 或其他外部 assets 目录

当前测试覆盖：

- 运行时解析逻辑
- 宏 patch 逻辑
- `Full image` 对参考输出复现
- `Thumbnails` 对参考输出复现
- 自动修复路径对异常掩膜的单元测试

运行测试：

```powershell
python -m pytest tests -q
```

### 方法忠实性

论文指出上游 FAMeLeS 资源来自 Figshare DOI：`10.6084/m9.figshare.22354405`。

本仓库已采用 Option B：上游宏和参考数据默认放在仓库外部的 assets 目录中。运行时只会读取这些外部资源，并在临时工作目录中生成 patched 宏副本。

相关说明见：

- `docs/method.md`
- `docs/licensing.md`
- `docs/validation.md`
- `docs/limitations.md`

## 许可证

本仓库自写代码和文档采用 [MIT License](LICENSE.md)。

边界说明：

- MIT 许可适用于当前仓库中由 `leaf-measure` 项目编写的代码、脚本、文档和 skill 定义
- 上游 FAMeLeS 宏、试验输入和 golden 输出默认不随公开仓库分发
- 这些外部 assets 需要按其原始来源和原始条款单独获取，不受本仓库 MIT 许可覆盖

相关说明见：

- `docs/licensing.md`
- `docs/public-release-strategy.md`

<a id="english"></a>

[Read in English →](./README.en.md)

## 作者名片

<p align="center">
  <a href="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp"><img src="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp" width="800" alt="川柏同学的名片，含 GitHub 账号 Rimagination 和微信二维码。点击查看原图。"></a>
</p>

## Star History

<p align="center">
  <a href="https://www.star-history.com/?repos=Rimagination%2Fleaf-measure&amp;type=date&amp;legend=top-left">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Rimagination%2Fleaf-measure&amp;type=date&amp;legend=top-left&amp;theme=dark">
      <img src="https://api.star-history.com/svg?repos=Rimagination%2Fleaf-measure&amp;type=date&amp;legend=top-left&amp;theme=light" width="720" alt="GitHub Star 变化曲线 · Rimagination/leaf-measure">
    </picture>
  </a>
</p>

[查看交互版 Star History](https://www.star-history.com/?repos=Rimagination%2Fleaf-measure&type=date&legend=top-left)
