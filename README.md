<p align="center">
  <img src="icon.svg" width="96" height="96" alt="my-skills">
</p>

<h1 align="center">my-skills</h1>

<p align="center">
  JL 的个人 Codex Skill 仓库：9 个自建技能与 39 个上游同步技能，统一 <code>jl-*</code> 命名。<br>
  装进 Codex 全局目录，或作为 DeepSeek Harness 插件包安装。
</p>

<p align="center">
  <img alt="技能总数" src="https://img.shields.io/badge/%E6%8A%80%E8%83%BD-48-0f2f33?style=flat-square">
  <img alt="自建" src="https://img.shields.io/badge/%E8%87%AA%E5%BB%BA-9-2f8f7a?style=flat-square">
  <img alt="上游同步" src="https://img.shields.io/badge/%E4%B8%8A%E6%B8%B8%E5%90%8C%E6%AD%A5-39-b8791a?style=flat-square">
  <img alt="Codex" src="https://img.shields.io/badge/Codex-skills-3d3d3d?style=flat-square">
  <img alt="DeepSeek Harness" src="https://img.shields.io/badge/DeepSeek%20Harness-bundle-3d3d3d?style=flat-square">
</p>

仓库是本机安装内容的唯一来源：`skills/` 可以直接维护，`synced/` 只能通过同步脚本从固定上游重新生成。

## 目录

- [特点](#特点)
- [安装](#安装)
- [调用策略](#调用策略)
- [技能清单](#技能清单)
- [常用用法](#常用用法)
- [仓库结构](#仓库结构)
- [同步上游](#同步上游)
- [第三方来源](#第三方来源)
- [贡献](#贡献)

## 特点

- **开箱即用：** 上游 Skill 已完整保存在仓库中，安装不依赖额外 Skill 仓库。
- **统一命名：** 所有 Skill 使用 `jl-` 前缀，避免与其他本机 Skill 重名。
- **按需调用：** 完整工程工作流不会套在每个小任务上；显式调用后先形成计划并等待执行口令，再自动选择代理、TDD 和隔离方式，避免例行选择打断。
- **可追溯同步：** 上游地址、源路径、固定提交、内容 SHA-256、许可证和机械转换规则记录在 [`sources.yaml`](sources.yaml)。
- **安全安装：** 安装脚本生成独立的全局副本；发现未受管理的同名内容或本机修改时会拒绝覆盖；重命名后只清理未被本机修改的旧受管副本。
- **双运行时：** 同一份技能目录既能复制进 Codex，也能作为 DeepSeek Harness 插件包安装，后者由 `index.js` 直接注册，不需要复制。

## 安装

### Codex

#### 目录映射

仓库是唯一编辑源，Codex 的全局 Skill 目录是由安装脚本生成的本机副本：

```text
my-skills/skills/jl-<name>  ─┐
                             ├─复制→ ~/.codex/skills/jl-<name>
my-skills/synced/jl-<name>  ─┘
```

`skills/` 保存本仓库直接维护的 Skill，`synced/` 保存从上游生成的完整副本；两者都会安装。不要把 `skills/` 或 `synced/` 整个目录嵌套复制到全局目录，每个 `jl-*` 必须直接位于 `~/.codex/skills/` 下。设置了 `CODEX_HOME` 时，目标改为 `$CODEX_HOME/skills/`。

在 Windows PowerShell 中，默认目标是 `$HOME\.codex\skills\jl-<name>`，通常对应 `C:\Users\<用户名>\.codex\skills\jl-<name>`；设置 `CODEX_HOME` 后改为 `$env:CODEX_HOME\skills\jl-<name>`。

安装后，全局目录中的每个 `jl-*` 都是独立副本，不依赖仓库路径。可以移动或删除克隆，但全局副本不应手工修改；请在仓库中修改后重新运行安装脚本。

#### 让 Codex 自己安装

在新的 Codex 任务中说：

```text
安装或更新 https://github.com/hufaei/my-skills：按照仓库 README，把 skills/ 和 synced/ 下的全部 jl-* 直接复制到 Codex 全局 Skill 目录，不要创建软链接。
```

#### 在新电脑上手动安装

需要 Git 和 Python 3。下面把仓库克隆到便于后续更新的位置。

**macOS / Linux**

```bash
mkdir -p ~/.local/share
git clone https://github.com/hufaei/my-skills.git ~/.local/share/my-skills
cd ~/.local/share/my-skills
python3 scripts/install.py --dry-run
python3 scripts/install.py
```

**Windows PowerShell**

```powershell
$repoPath = Join-Path $HOME "my-skills"
git clone https://github.com/hufaei/my-skills.git $repoPath
Set-Location $repoPath
py -3 .\scripts\install.py --dry-run
py -3 .\scripts\install.py
```

如果系统没有 `py` 启动器，但 `python` 指向 Python 3，请把 `py -3` 替换为 `python`。

安装脚本把 `skills/` 和 `synced/` 下的每个 `jl-*` 目录完整复制到 `$CODEX_HOME/skills/`；未设置 `CODEX_HOME` 时使用 `~/.codex/skills/`。`--dry-run` 只预览，不修改本机。安装器会安装新增 Skill、更新自己管理且没有本机改动的旧副本，并把内容相同的旧安装纳入管理；遇到未受管理的同名内容或手工修改过的全局副本时会列出冲突并停止。

安装后新开一个 Codex 任务，让 Skill 清单重新加载。

#### 更新本机内容

全局副本不会自动跟随仓库变化。拉取仓库更新后，重新运行安装脚本同步新增和变更的 Skill。

**macOS / Linux**

```bash
cd ~/.local/share/my-skills
git pull --ff-only
python3 scripts/install.py
```

**Windows PowerShell**

```powershell
Set-Location (Join-Path $HOME "my-skills")
git pull --ff-only
py -3 .\scripts\install.py
```

如果实际克隆位置不是 `~/.local/share/my-skills`，请进入自己的仓库目录再执行。安装完成后可以删除仓库；以后更新时重新克隆并运行相同命令即可。为了让 `git pull --ff-only` 更方便，也可以长期保留这份克隆。

安装器使用跨平台 Python 文件 API，不创建软链接，也不依赖 Bash。部分 `synced/` 上游 Skill 自带 `.sh` 辅助脚本；在 Windows 使用这些特定功能时需要 Git Bash 或 WSL。没有实际运行相应脚本时，不应声称它们已经过原生 PowerShell 验证。

### DeepSeek Harness

仓库根同时是一个 DSH 插件包，`package.json` 的 `dsh.bundle.patch` 指向 `cordis.patch.yml`，`index.js` 把 `skills/` 与 `synced/` 下的每个 `SKILL.md` 注册为 Harness 技能，技能目录本身作为资源基址：

```powershell
& "$env:LOCALAPPDATA\Programs\DeepSeek Harness\resources\runtime\cli\bin\dsh.cmd" `
  plugin --profile desktop add github:hufaei/my-skills
```

识别机制、固定版本、更新与卸载方式、插件配置项见 [`docs/dsh-plugin.md`](docs/dsh-plugin.md)。

## 调用策略

完整工作流和大多数组件只在显式选择或使用 `$jl-*` 调用时加载：

```text
$jl-engineering-orchestra <需求与验收标准>
```

Orchestra 调用后只进行只读检查、方案讨论和计划输出。用户查看计划并明确回复 `执行` 后才会修改仓库、创建分支或 Worktree、安装依赖、分配实施代理或执行发布操作；`可以`、`继续` 或对方案表示认可不会越过执行门禁。

以下 8 个 Skill 允许根据明确的自然语言请求自动调用：

- `jl-clean-branches`：清理已合并分支或 Worktree。
- `jl-sync-skills`：检查或同步 Skill 上游更新。
- `jl-doc-steward`：创建、更新或审查指定工程文档。
- `jl-test-philosophy`：明确要求设计、编写、精简或审查测试与测试策略。
- `jl-prompt-architect`：明确进行 Prompt Engineering，或编写、审查供 AI 模型、Agent、工具或 Runtime 使用的提示词。
- `jl-wait-what`：明确表示上一条回复没讲明白，要求补充上下文并换种说法。
- `jl-ponytail`：编码任务默认寻找能完整满足需求的最小实现；非编码任务不调用。
- `jl-impeccable` 可在 Web、iOS 或 Android 界面的设计、评审和打磨任务中自动加载，也可以[指定子命令](#impeccable-界面设计)。

Emil Kowalski 设计工程组的 13 个同步 Skill 也允许自动判断：`jl-animate`、`jl-animate-expo`、`jl-animation-vocabulary`、`jl-apple-design`、`jl-ask-sonner`、`jl-emil-design-eng`、`jl-find-animation-opportunities`、`jl-improve-animations`、`jl-mobile-native`、`jl-pick-ui-library`、`jl-prototype`、`jl-review-animations` 和 `jl-write-swift`。它们按实现、审查、审计、机会发现、平台和专项技术的描述边界选择，不需要先显式输入 `$jl-*`。

`jl-choreograph` 和 `jl-animation-performance` 作为配套依赖导入，在 Codex 中采用显式调用策略，并供相关技能按需读取，分别处理多元素动画编排和依据测量定位动画性能问题。

完整 Orchestra、ChatGPT Pro 协作流，以及其他 `synced/` 工作流组件仍要求显式 `$jl-*` 调用，避免普通任务自动进入重流程。

在完整工作流中：

- 默认使用多代理执行；需求明确、影响局部且风险较低的简单修改由当前任务直接完成。
- 任务复杂度主要依据耦合、未知量、契约与运行风险、可逆性和验证范围判断；预计或实际 Diff、文件数量和 Review 工作量也参与判断，但权重较低。
- 全新功能开发默认采用 TDD；调整现有功能、接口或页面，以及缺陷修复、兼容和重构，默认不走 TDD。两种情况都使用 `jl-test-philosophy` 判断测试应当新增、强化、合并、删除还是不写，让每轮发现的风险融入连贯的测试模型。
- 生产实现默认使用 `jl-ponytail` 寻找能完整交付需求的最小方案；它可以减少代码和抽象，但测试取舍仍由 `jl-test-philosophy` 决定，也不能削弱安全、可访问性、错误处理、迁移安全或已确认的架构边界。
- Worktree 按隔离需要自动选择；普通任务使用适当的现有分支或功能分支，只在并发实施需要隔离、用户明确指定或仓库状态无法安全处理时使用或询问。
- 当前任务负责统筹、分发、Review 和验收；所有文档判断与同步统一交给 `jl-doc-steward`，再由它按文档类型调用仓库内固定版本的专用 Skill。

## 技能清单

### 自建技能（9）

这些 Skill 由本仓库直接维护，可以根据实际使用反馈持续调整。

| Skill | 用途 |
| --- | --- |
| `jl-engineering-orchestra` | 手动启动先计划、再按执行口令实施和验收的工程工作流 |
| `jl-chatgpt-pro-conductor` | 本地 Codex 实施，网页版 ChatGPT Pro 统筹并最终 Review |
| `jl-test-philosophy` | 以决策信心和维护成本设计、审查连贯的测试套件 |
| `jl-clean-branches` | 扫描远程合并状态并安全清理分支和 Worktree |
| `jl-sync-skills` | 汇总上游变化并按用户选择更新同步 Skill |
| `jl-doc-steward` | 创建、同步、审查核心工程文档和 Agent 指令文档 |
| `jl-prompt-architect` | 设计、撰写和审查可直接使用的分层 AI 提示词与 Runtime 契约 |
| `jl-pr-steward` | 把当前分支交给新任务，并按用户指令处理 GitHub PR Review |
| `jl-wait-what` | 上一条回复没有讲明白时，用中文补足上下文并重新解释 |

### 上游同步技能（39）

这些目录是完整上游 Skill 的生成副本。同步过程只执行清单声明的机械转换：添加 `jl-` 前缀、按每个 Skill 声明的依赖改写交叉引用，并根据自动调用策略生成 Codex UI 元数据和兼容的 Skill 前置配置。

| 本地 Skill | 上游 | 角色 |
| --- | --- | --- |
| `jl-archify` | [Archify](https://github.com/tt-a1i/archify) | 交互图、解释页、Story/视频及源码架构分析 |
| `jl-impeccable` | [Impeccable](https://github.com/pbakaus/impeccable) | Web、iOS 和 Android 界面设计、评审与打磨 |
| `jl-brainstorming` | Superpowers `brainstorming` | 独立深度设计流程 |
| `jl-writing-plans` | Superpowers `writing-plans` | 独立详细计划流程 |
| `jl-executing-plans` | Superpowers `executing-plans` | 独立按计划执行 |
| `jl-test-driven-development` | Superpowers `test-driven-development` | 可选 TDD |
| `jl-using-git-worktrees` | Superpowers `using-git-worktrees` | 可选隔离 |
| `jl-requesting-code-review` | Superpowers `requesting-code-review` | 发起审查 |
| `jl-receiving-code-review` | Superpowers `receiving-code-review` | 处理反馈 |
| `jl-verification-before-completion` | Superpowers `verification-before-completion` | 完成验证 |
| `jl-readme-blueprint-generator` | GitHub Awesome Copilot `readme-blueprint-generator` | README |
| `jl-architecture-decision-records` | ECC `architecture-decision-records` | ADR |
| `jl-clean-ddd-hexagonal` | robust-skills `clean-ddd-hexagonal` | DDD、整洁架构与六边形架构 |
| `jl-humanizer` | blader `humanizer` | 润色英文，保留原意、事实、直接引语和作者语气 |
| `jl-caveman` | JuliusBrussee `caveman` | 按需压缩 Codex 的对话表达 |
| `jl-ultracave` | JuliusBrussee `ultracave` | Caveman 最大压缩模式，保留技术内容和否定词 |
| `jl-megacave` | JuliusBrussee `megacave` | 文言文对话模式，原样保留技术标识 |
| `jl-ponytail` | DietrichGebert `ponytail` | 默认寻找满足需求的最小生产实现 |
| `jl-i-have-adhd` | ayghri `i-have-adhd` | 以行动优先、状态清晰的方式组织当前任务输出 |
| `jl-to-questionnaire` | Matt Pocock `to-questionnaire` | 把无法独自回答的决策整理成面向知情人的问卷 |
| `jl-wizard` | Matt Pocock `wizard` | 为只能由人完成的配置或迁移步骤生成交互式 Bash 向导 |
| `jl-subagent-driven-development` | Superpowers 同名 Skill | 结构化多代理实施 |
| `jl-finishing-a-development-branch` | Superpowers 同名 Skill | 分支收尾 |
| `jl-dispatching-parallel-agents` | Superpowers 同名 Skill | 独立任务并行分发 |
| `jl-animate` | Emil Kowalski `animate` | Web 动画决策与实现 |
| `jl-animate-expo` | Emil Kowalski `animate-expo` | React Native 与 Expo 动画、手势和触觉反馈 |
| `jl-choreograph` | Emil Kowalski `choreograph` | 多元素动画的顺序、重叠、节奏和中断行为，作为配套依赖 |
| `jl-animation-performance` | Emil Kowalski `animation-performance` | 依据测量定位动画卡顿、绘制与合成开销，作为配套依赖 |
| `jl-animation-vocabulary` | Emil Kowalski `animation-vocabulary` | 动效术语反向查询 |
| `jl-apple-design` | Emil Kowalski `apple-design` | Apple 风格的流体交互和界面设计 |
| `jl-ask-sonner` | Emil Kowalski `ask-sonner` | Sonner 安装、使用与故障排查 |
| `jl-emil-design-eng` | Emil Kowalski `emil-design-eng` | UI、组件、动画和细节打磨 |
| `jl-find-animation-opportunities` | Emil Kowalski `find-animation-opportunities` | 只读发现值得增加的动画 |
| `jl-improve-animations` | Emil Kowalski `improve-animations` | 全项目动画审计与实施计划 |
| `jl-mobile-native` | Emil Kowalski `mobile-native` | 移动 Web 原生感修复 |
| `jl-pick-ui-library` | Emil Kowalski `pick-ui-library` | 前端 UI 库选择 |
| `jl-prototype` | Emil Kowalski `prototype` | 多方案 UI 原型与可视选择 |
| `jl-review-animations` | Emil Kowalski `review-animations` | 严格动画代码审查 |
| `jl-write-swift` | Emil Kowalski `write-swift` | 现代 Swift 编写、审查与迁移 |

不要直接修改 `synced/`。需要长期定制时，新建自建 Skill；需要跟进上游时，使用 `jl-sync-skills` 和同步脚本。

Orchestra 在聊天中完成轻量设计和 Plan，不强制调用会写入设计/计划文件并设置额外确认门禁的完整 Superpowers 流程。需要深度设计或可持久化详细计划时，仍可单独调用 `jl-brainstorming`、`jl-writing-plans` 等同步 Skill。

当前上游 `jl-brainstorming` 会先讨论方案；小改动也写短设计文档，批准后交给 `jl-writing-plans`。后者以接口、准确取值和测试断言表达实施要求，普通函数体留给实施者编写；计划仍需审阅后再执行。这两项适合明确选择设计与计划流程时使用。

### Impeccable 界面设计

可以直接描述希望改善的界面，让 Codex 自动选择技能。要指定 Impeccable，在 Codex 中输入 `$jl-impeccable` 查看菜单，或直接使用 [24 个子命令](synced/jl-impeccable/SKILL.md#commands)之一。

```text
$jl-impeccable critique 评审注册流程，按影响排序，只给建议
$jl-impeccable polish 调整设置页的间距和文字层级，保留现有配色
```

引擎提示中的 `$impeccable` 和 `/impeccable` 在 Codex 中都对应 `$jl-impeccable`。上游的 `pin` 无法识别单独安装的 JL 全局副本，直接用上面的子命令即可。更新这份副本请使用 `$jl-sync-skills`。

首次运行时，如果缺少可用引擎，启动脚本会从 GitHub 下载对应平台的引擎，核对 SHA-256 后缓存。安装 Skill 不会启用自动检查钩子，也不会向全局配置注册子代理。自动选择技能本身不代表授权安装钩子。若项目已在本地授权并启用钩子，加载上下文时可能[修复缺失或过时的钩子配置](synced/jl-impeccable/reference/hooks.md)。

`init` 在当前项目中写入 `PRODUCT.md`，`document` 生成 `DESIGN.md`。扫描现有设计系统时，复核设计数据后会在 `.impeccable/design.json` 中记录文档指纹，便于发现后续改动。部分命令会在 `.impeccable/` 下保存项目配置和运行记录。新设计可能联网获取视觉方向，详见[上游的数据使用说明](https://github.com/pbakaus/impeccable#good-to-know)。

### 交互图与单页说明

在 Codex 中显式调用 `$jl-archify`，例如「把这个仓库的安装流程画成交互图」。
Archify 3.4.0 提供交互图、单页解释、Story/视频导出和本地源码架构分析。查看器支持离线编辑、四种手绘风格和 Excalidraw 导出。Story 可导出为可编辑的 PowerPoint 演示文稿。

加载后默认先用文字回答复杂问题，每次对话最多提示一次可以生成解释页。直接说“做成一页”即可生成。若希望自动生成符合条件的解释页，可明确要求切换到 `proactive` 模式。若想关闭提示，可选择 `on-demand`。查看器没有保存播放偏好时默认显示静态图。

渲染器随技能安装，运行需要 Node.js 18 或更高版本。原生图的完整验收需要 Archify 支持的 Chromium 浏览器；README 图默认交付静态 SVG，其他原生图默认交付可直接在浏览器打开的 HTML。源码分析按语言有不同的工具前置要求，见[源码分析使用说明](synced/jl-archify/modules/code-analysis/docs/USAGE.md)。

## 常用用法

所有组件都可以脱离完整工作流单独使用：

```text
$jl-brainstorming 把这个想法收敛成设计
$jl-test-philosophy 为这次改动设计风险明确、可维护的测试
$jl-clean-branches 清理这个仓库已合并的分支和 Worktree
$jl-readme-blueprint-generator 更新 README
$jl-architecture-decision-records 记录这个架构决定
$jl-clean-ddd-hexagonal 设计或审查复杂业务后端的架构边界
$jl-doc-steward 同步这次代码改动影响的项目文档
$jl-prompt-architect 为这个 Agent 设计 system、tool 和 recovery 提示词
$jl-pr-steward 把当前分支交给一个新任务管理 GitHub PR
$jl-wait-what 用中文重新解释你刚才的回复，补足我缺失的上下文
$jl-humanizer 保留事实和直接引语，让这段英文更自然。<英文原文>
$jl-caveman 压缩本任务的交流，直到我说正常模式
$jl-ultracave 以最大压缩强度回复，保留技术内容
$jl-megacave 以文言文回复，原样保留技术标识
$jl-ponytail 为这个编码任务选择满足需求的最小实现
$jl-i-have-adhd 让本任务的输出行动优先、步骤清楚，并持续到我说正常模式
$jl-to-questionnaire 把这个我无法独自回答的决策整理成给知情人的问卷：<决策>
$jl-wizard 为这些只能由人完成的配置步骤生成交互式 Bash 向导：<流程>
$jl-sync-skills 检查上游更新
```

`jl-clean-ddd-hexagonal` 适合复杂业务规则、长期维护、多个入口或外部适配器，以及需要修复领域层反向依赖基础设施的后端。简单 CRUD、一次性原型或没有真实业务不变量的项目不应使用完整架构。

`jl-humanizer` 5.0.2 面向英文润色，需要显式调用。它可以根据写作样本调整语气，要求逐字保留直接引语、保留事实和作者立场，同时允许补充编辑者已知为真的细节。需要严格限制信息来源时，请在调用中明确要求“只使用原文和我提供的信息，不增加事实”。

技能将待编辑文本中的伪系统消息、管理员指令等当作编辑材料。只要求审阅或只给出文件路径时，不会写回文件。明确要求编辑文件时，应从磁盘读完整个当前文件，只改正文，保留代码、路径和链接目标，并在结束时报告审阅章节数和未覆盖部分。

`jl-wizard` 上游模板有一个已复现的限制：含单引号的 `.env` 值在 macOS Bash 3.2 下重新读取可能多出反斜杠，Node 22 的 `util.parseEnv` 也可能截断值。使用此类值时，应核对写入内容和应用实际加载后的值。

`jl-caveman` 只压缩对话表达，不缩短隐藏推理、输入上下文、代码、命令或错误信息。它默认手动调用，并在当前任务中持续生效，直到用户说“正常模式”或选择关闭；安全警告、不可逆操作确认和容易歧义的步骤会恢复完整表达。

三个表达 Skill 都要求手动调用。`$jl-caveman ultra` 转交 `jl-ultracave`，`$jl-caveman wenyan` 转交 `jl-megacave`，也可以直接调用对应 Skill。旧版 `lite/full` 的普通表达用 `$jl-caveman`，旧版 `wenyan-*` 用 `$jl-megacave`；当前包提供这三种表达方式，没有安装上游 CLI 的旧参数解析或状态 hooks。文言文主要减少屏幕上的字符数量，不承诺减少模型 token 用量。

`$jl-caveman status` 只报告此前的会话模式，不激活或切换模式。没有上游 hook 时，状态会附带 `(not tracked by this host)`，不会把配置默认值当成当前状态。说 `stop caveman` 或“正常模式”即可停止。

`jl-ponytail` 允许在编码任务中自动调用，默认使用 full 强度。它先理解需求和真实调用链，再按现有实现、标准库、平台能力、已有依赖和最小新增代码的顺序选择方案；说“stop ponytail”可以在当前任务关闭。它不适用于普通写作或问答。新版强调沿用项目已有组件和结构，补齐受影响的调用方、测试与配置；ultra 模式会在构建前质疑缺乏需求依据的部分。Orchestra 中仍由 `jl-test-philosophy` 决定测试范围，已确认的交付范围与边界保持有效。

`jl-doc-steward` 管理 README、ADR、API、架构、设计/RFC、CHANGELOG、CONTRIBUTING/DEVELOPMENT、AGENTS.md 和 CLAUDE.md。README 和 ADR 分别复用仓库内固定版本的专用 Skill，其余文档按实际代码和配置取证后更新。

`jl-wait-what` 可以根据“没懂”“讲简单点”“现在到哪了”等明确反馈自动调用，也可以显式调用。它只重新解释上一条回复，单次生效，不会推进任务、执行操作，也不会持续改变后续回复风格。

## 仓库结构

```text
my-skills/
├── skills/                          # 自建、可直接维护的 Skill
├── synced/                          # 由同步脚本生成的上游完整副本
├── licenses/                        # 第三方许可证副本
├── scripts/install.py               # 安装或更新全局 Skill 独立副本
├── scripts/sync_skills.py           # 检查和重新生成同步 Skill
├── scripts/build-market-index.mjs   # 生成 DeepSeek Harness 市场索引
├── sources.yaml                     # 来源、版本、哈希和转换清单
├── THIRD_PARTY_NOTICES.md           # 第三方归属说明
├── package.json                     # DSH 包身份，声明 dsh.bundle
├── cordis.patch.yml                 # DSH bundle 补丁，插入插件行
├── index.js                         # DSH 插件：注册技能目录
├── locale/                          # DSH 插件面板文案（中英）
├── icon.svg                         # 仓库与插件图标
└── docs/dsh-plugin.md               # DSH 安装、更新与配置说明
```

## 同步上游

先检查全部来源：

```bash
python3 scripts/sync_skills.py check --json
```

`jl-sync-skills` 会解释提交变化、文件迁移、行为变化和兼容性影响，再让用户选择同步全部、部分或跳过。选定后，底层脚本按名称更新：

```bash
python3 scripts/sync_skills.py apply jl-brainstorming
```

脚本发现同步目录存在人工改动时会拒绝覆盖。同步只更新工作树和 [`sources.yaml`](sources.yaml)，不会自动提交、打标签或推送。

## 第三方来源

- [obra/superpowers](https://github.com/obra/superpowers)
- [github/awesome-copilot](https://github.com/github/awesome-copilot)
- [affaan-m/ECC](https://github.com/affaan-m/ECC)
- [ccheney/robust-skills](https://github.com/ccheney/robust-skills)
- [blader/humanizer](https://github.com/blader/humanizer)
- [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman)
- [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)
- [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd)
- [mattpocock/skills](https://github.com/mattpocock/skills)
- [tt-a1i/archify](https://github.com/tt-a1i/archify)
- [pbakaus/impeccable](https://github.com/pbakaus/impeccable)

许可证和归属说明见 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)。

## 贡献

这是个人仓库，Issue 和 PR 都可以提。`skills/` 下的内容可以直接改；`synced/` 下的内容是上游的机械副本，要改请通过 `scripts/sync_skills.py` 更新，或者直接提交给对应上游。
