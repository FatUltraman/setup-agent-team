![你 + Codex，就是一支完整的 AI 开发团队](./assets/banner-zh-CN.png)

# AI 开发团队（setup-agent-team）

**简体中文** · [English](./readmes/README.en.md) · [日本語](./readmes/README.ja.md) · [Русский](./readmes/README.ru.md) · [한국어](./readmes/README.ko.md)

![Codex Skill](https://img.shields.io/badge/Codex-Skill-20252b) ![Workflow 1.1.1](https://img.shields.io/badge/Workflow-1.1.1-2563eb) ![English instructions](https://img.shields.io/badge/SKILL.md-English-147d64)

让 Codex 把读项目、写代码和验收分给不同的代理。你只和主会话交流。

[安装](#安装) · [新项目怎么用](#新项目怎么用) · [已有项目怎么用](#已有项目怎么用) · [进度同步与恢复](#进度同步与恢复) · [工作原理](#工作原理) · [更新](#更新)

## 搜的是 Vue，为什么结果又变回了 React？

假设你在开发一个技术文档站，收到这样一条反馈。

> 我先搜了 React，马上改搜 Vue。Vue 的结果刚显示出来，列表就跳回了 React。能帮我修一下吗？

单独搜哪个词都正常，两次请求也都返回了 `200 OK`。要复现这个 Bug，关键是让**先发出的请求最后返回**。

| 角色 | 这次怎么做 |
| --- | --- |
| Lead · 主会话 | 和你确认预期行为，把修改范围限定在前端搜索组件 |
| Scout · 调查员 | 从输入框追到更新列表的代码，找出哪一步允许旧响应覆盖新结果 |
| Verifier · 验收工程师 | 先写好复现步骤，在旧版页面上验证，再用同样的步骤独立验收修复 |
| Builder · 开发工程师 | 给搜索请求编号，只有最新请求的响应才能更新列表 |

**加 300 毫秒防抖就够了吗？** 防抖能减少请求次数。可一旦 React 的请求已经发出，它仍可能比 Vue 的请求更晚返回。验收时，先让页面显示 Vue 的结果，再放行 React 的响应。此时列表仍应显示 Vue 的结果。

## 安装

使用支持自定义子代理的 Codex 客户端。下面三种方法任选一种，在用户目录安装一次即可。

### 让 Codex 帮你安装

把这段话发给 Codex。

```text
请从 https://github.com/FatUltraman/setup-agent-team
安装用户级 Skill setup-agent-team，供所有项目使用。
请确认 SKILL.md 和 references/git.md 均已安装，暂不在任何项目中初始化团队。
```

### 用 Git 安装

在 PowerShell、macOS 或 Linux 终端执行以下命令。它会安装仓库的默认分支。

```bash
git clone https://github.com/FatUltraman/setup-agent-team.git "$HOME/.agents/skills/setup-agent-team"
```

### 手动安装

从 [Releases](https://github.com/FatUltraman/setup-agent-team/releases) 下载 v1.1.1 或更高版本的 `setup-agent-team.zip`。解压后，将整个 `setup-agent-team` 文件夹放到下表所示位置。如果没有安装包，也可以按下面的目录结构分别保存 [SKILL.md](./SKILL.md) 和 [references/git.md](./references/git.md)。

| 系统 | 安装后的文件夹 |
| --- | --- |
| Windows | `%USERPROFILE%\.agents\skills\setup-agent-team` |
| macOS / Linux | `~/.agents/skills/setup-agent-team` |

```text
setup-agent-team/
├── SKILL.md
└── references/
    └── git.md
```

Git 规则仅在需要时读取。安装 Skill 无需额外安装 Python 或 Node.js，开发任务仍需项目自己的运行环境。

在 Codex 输入框里键入 `$setup-agent-team`，确认能选到它。看不到时可重启 Codex。已装过同名 Skill 的用户请先检查原安装位置，避免出现两个同名条目。详见 [Codex Skills 文档](https://learn.chatgpt.com/docs/build-skills)。

## 新项目怎么用

在 Codex 中打开新项目文件夹，新建聊天。根据你想做的事，选一条发送。

> [!IMPORTANT]
> 在全新空目录里只发送 `$setup-agent-team`，会触发演示任务。想先讨论需求，请用下面第一条，明确要求跳过演示。

### 只建团队，先不写代码

```text
$setup-agent-team

为当前新项目建立 AI 开发团队。仅初始化团队，跳过演示。
不创建业务代码，不预先决定技术选型。
保留已有资料，未确定的内容留待后续讨论。
项目文档使用简体中文。完成后等待我的下一步指令。
```

完成后，建议在**同一个项目目录**下新建聊天，便于加载新指令和角色。接下来直接聊需求。

```text
我想做一个个人记账工具，支持分类统计和数据导出。
先一起讨论需求和技术方案，暂时不写代码。
```

### 已经有具体任务

```text
$setup-agent-team

TASK：开发一个本地 Markdown 笔记工具，支持创建、编辑和搜索。
用本地文件存储。请验证重启后能搜到刚保存的笔记。
```

有现成需求文档，也可以把任务写成「阅读需求文档，先给出总体设计，等我确认后再写代码」。需要限定实现范围时，补一行 `SCOPE`，写明允许修改的目录或文件。

### 只想跑个演示

找一个专门用于体验的空文件夹，只发送这一行。

```text
$setup-agent-team
```

演示会用本机已有的运行环境编写一个发布说明生成工具。验收时要打开实际导出的 Markdown 文件，检查版本号、Unicode 字符和条目顺序。输入空白条目时，应报错且不生成文件。

## 已有项目怎么用

项目开发到一半，建议**在原会话做交接，在同一项目的新会话里接着做**。有些设计决定可能只在聊天中讨论过。

### 1. 在原会话里接入

等正在进行的工作停在合适的位置，发送下面这段话。

```text
$setup-agent-team

请将当前项目接入 AI 开发团队。利用当前可用的会话上下文和项目资料，
整理已确认的需求、设计决策、明确否决的方案和开发规范。

区分已完成、正在做、已确认但尚未实现的工作。
列出待确认的问题和下一步计划。将交接信息写入团队工作手册，
已有文档优先引用，无法确认的内容保留为待确认。

保留原有项目结构、业务代码和未提交的修改。
本次只做团队初始化和交接，不继续开发，不创建演示程序。
```

没有原会话也能接入。请提供关键文档的位置，补充仍然有效、但尚未写进文件的决定。新会话能利用的历史信息有限。

### 2. 核对交接

打开 `docs/agent-team.md`，重点检查未完成事项和待确认的决策。再看 `AGENTS.md`，确认原有项目规范仍然保留。

看到 `READY FOR TASK` 表示配置已建立。要确认子代理是否真的运行过，还要看调用记录。

### 3. 在同一项目中新建聊天

下面这条请求只做调查，可以帮你检查新会话是否理解了开发进度。

```text
请阅读 AGENTS.md 和 docs/agent-team.md。
检查 team_scout、team_builder、team_verifier 是否可用。

实际调用 team_scout 调查当前开发状态，
调用 team_verifier 梳理下一项任务的验收要求。

告诉我哪些角色实际运行了、已确认的重要决策、未完成事项，
以及你建议从哪里继续。指出无法核实的内容。
全程只读，不修改文件，不开始业务开发。
```

这一步没有要求 Builder 写代码。等到第一次实际开发，再看它的实现和验收结果。

## 平时怎么使用

每个项目通常只需初始化一次。日常开发直接说需求，无需重复调用 Skill。

**讨论方案**

```text
分析现有的数据库设计。先讨论迁移风险，不修改代码。
```

**修复缺陷**

```text
快速连点两次保存会产生重复记录。请先复现，再修复。
验收时从界面连点保存，并核对数据库里新增了几条记录。
```

**单独验收**

```text
请让 team_verifier 从搜索页面独立验收这次修复。
先搜 React，等请求发出后改搜 Vue。让 Vue 先返回，React 最后返回。
记录两次响应到达后页面分别显示了什么，列出未能执行的检查。
```

## 进度同步与恢复

**同一项任务可以继续在原会话聊。** 上下文压缩后，如果发现缺少信息，团队会先查交接记录。切换开发阶段时，可以同步进度，再在同一项目目录新建会话。

完成重要任务、确认关键决策或收到同步请求时，主会话只更新 `docs/agent-team.md` 中有变化的内容。恢复时按需核对代码、Git 状态和 `RUN.md`。这不会保存完整聊天，也不依赖提前收到压缩提醒。

已有项目请先按[更新](#更新)章节升级一次项目工作流。之后直接发送下面的提示词，无需重复调用 Skill。

**原会话中同步**

```text
同步当前进度，记下已确认和否决的方案、未完成事项和下一步。只更新交接记录，不写业务代码，不提交。
```

**新会话或压缩后恢复**

```text
请从交接记录恢复进度，核对当前代码，说明上次做到哪里、还有哪些疑问、下一步做什么。先只读，等我确认。
```

## 工作原理

```mermaid
flowchart TD
    A["Lead 明确任务"] --> B["Scout 调查项目"]
    A --> C["Verifier 制定验收标准"]
    B --> D["确定范围并运行基线检查"]
    C --> D
    D --> E["Builder 实现"]
    E --> F["Verifier 独立验收"]
    F -->|通过| G["汇总结果与证据"]
    F -->|首次失败| H["Builder 修复一次"]
    H --> I["Verifier 按原标准复验"]
    I -->|通过| G
    I -->|失败或无法执行| J["报告问题与未完成项"]
    F -->|无法执行| J
    G --> K["记录结果并复盘"]
    J --> K
```

### 先确定怎么验收

条件允许时，Scout 调查代码，Verifier 同时制定验收方案。两者完成后，Lead 确定允许修改的范围、验收标准和测试命令。修复缺陷时先复现问题，单独记录项目原有的失败。

### 把实现和验收分开

Builder 负责实现，不能擅自修改验收标准或独立测试数据。Verifier 拿到需求、基线和实际改动，从用户真正使用的入口检查。Lead 不把 Builder 的自评转交给 Verifier。

第一次验收失败后，Builder 有一次针对性修复机会。复验仍未通过，或必要检查无法运行，团队会停下并说明原因。

| 状态 | 含义 |
| --- | --- |
| `PASS` | 必要检查全部实际执行并通过 |
| `PARTIAL` | 部分完成，仍有未完成或未验证的内容 |
| `BLOCKED` | 存在阻塞，无法继续 |
| `READY FOR TASK` | 团队已配置，等待具体任务 |

## 它怎么自我改进

假设在两次修改数据库结构后，团队都到验收阶段才发现旧数据库无法升级。根据 `RUN.md` 中的记录，团队可以提出一项具体改动。

```diff
  检查数据库读写功能。
+ 涉及表结构变更时，先用上一版数据库的副本验证升级过程。
```

每轮最多提出一项建议。经你批准后，团队用相同的起点、任务、模型设置、预算和验收标准对比新旧流程。例如，检查所有必要测试仍然通过时，返工次数有没有减少。

只有检查通过且指标改善，才保留改动。无法有效比较时标记为 `UNVERIFIED`。改进范围限于项目流程和角色指令，不训练模型，也不扩大权限。

## 项目里会增加哪些文件

安装 Skill 和初始化项目是两步操作。初始化时，Codex 在目标项目中创建或补充以下六个文件。

| 文件 | 作用 |
| --- | --- |
| `AGENTS.md` | 项目入口、任务委派规则和完成标准 |
| `.codex/agents/team_scout.toml` | 调查员职责 |
| `.codex/agents/team_builder.toml` | 开发工程师职责 |
| `.codex/agents/team_verifier.toml` | 验收工程师职责 |
| `docs/agent-team.md` | 工作手册、版本、项目背景和交接信息 |
| `RUN.md` | 实际参与的角色、命令、结果及未执行的检查 |

初始化和更新时，团队会检查 Git 是否可用。没有 Git 时会提示一次并继续，不会要求安装。若要启用本地版本管理，团队会先征得你的同意。已有项目还没有提交历史时，团队会先保存接入前的版本。如果仓库里已有未提交的修改，会先请你决定如何处理。

启用后，主会话会分别提交通过检查的团队配置、工作流更新和独立任务，不会自动推送到 GitHub。`RUN.md` 默认留在本地，已由 Git 跟踪的文件保留原有规则。

各项目独立维护。提交到公开仓库前，请检查交接文档和执行记录，移除凭据、客户资料和内部路径。

## 更新

**先更新用户级 Skill。** 如果通过 Git 安装且没有本地定制，可以执行以下命令。

```bash
git -C "$HOME/.agents/skills/setup-agent-team" pull --ff-only
```

手动升级时，请把同一版本的 `SKILL.md` 和 `references/git.md` 放入原安装目录，保留本地定制。从 v1.0.0 升级时需要新增 `references` 子目录。

**再选择要升级的项目。** 更新本地 Skill 不会自动改动已接入的项目。打开需要升级的项目，发送下面这段话。

```text
$setup-agent-team

请按当前 Skill 更新本项目的团队工作流。
保留已有项目规范、角色定制、设计决策、交接信息和运行记录。
只做必要的增量更新，验证配置，简要说明改动和当前版本。
```

## 常见问题

<details>
<summary>一定要新建聊天吗？</summary>

如果当前会话已经加载项目指令和新角色，可以继续使用。角色没有加载时，请在同一目录新建会话，使用初始化报告提供的接续提示词。无需重新初始化。

</details>

<details>
<summary>需要指定模型吗？</summary>

角色文件默认沿用当前会话的模型和推理设置。Skill 没有绑定特定型号。

</details>

<details>
<summary>原项目已有 AGENTS.md，或没有使用 Git，怎么办？</summary>

Skill 要求保留已有指令并做必要补充。所需修改与未完成的工作冲突时，先停下来说明。没有 Git 也可以接入，但检查代码差异和准备隔离副本时可能受限。

</details>

<details>
<summary>能节省 Token 吗？</summary>

多代理分别读取上下文和使用工具，通常比单代理完成同类任务消耗更多 Token。简单改动可以直接要求主会话自行处理。

</details>

<details>
<summary>怎么知道子代理真的运行了？</summary>

查看 Codex 中的子代理活动和 RUN.md 中记录的实际角色。无法使用子代理时，主会话应明确说明是否改为顺序执行。角色的只读要求是工作约定，子代理仍继承主会话的权限。

</details>

<details>
<summary>能在其他编程助手中用吗？</summary>

这份工作流依赖 Codex 的项目指令和自定义代理机制。其他客户端的兼容性尚未验证。

</details>

## 使用边界

验收结果取决于可用的测试环境。缺少真实设备时，模拟测试只能说明模拟场景的表现。请以验收报告里实际运行的命令和观察到的结果为准。

欢迎通过 Issue 或 Pull Request 分享接入遗漏、独立验收发现的缺陷，或有数据支持的流程改进。请先移除项目敏感信息。

## 来源与致谢

团队分工、独立验收和改进试验参考了 [@beamnxw 的 Agent Engineering 提示词](https://x.com/beamnxw/status/2134315211058282628)。本项目将工作流整理成可重用的 Codex Skill，并补充已有项目交接和增量更新。

完整指令见 [SKILL.md](./SKILL.md) 和 [Git 参考文件](./references/git.md)。本仓库原创内容的许可见 [LICENSE](./LICENSE)，外部参考资料由各自作者提供。

- [OpenAI · Agent Skills](https://learn.chatgpt.com/docs/build-skills)
- [OpenAI · Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents)
- [OpenAI · AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- [OpenAI · Harness Engineering](https://openai.com/index/harness-engineering/)

## Star History

<a href="https://www.star-history.com/?repos=fatultraman%2Fsetup-agent-team&amp;type=date&amp;legend=top-left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=fatultraman/setup-agent-team&amp;type=date&amp;theme=dark&amp;legend=top-left" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=fatultraman/setup-agent-team&amp;type=date&amp;legend=top-left" />
    <img alt="GitHub 星标数量变化趋势图" src="https://api.star-history.com/chart?repos=fatultraman/setup-agent-team&amp;type=date&amp;legend=top-left" />
  </picture>
</a>
