<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-banner-zh-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-banner-zh.svg" />
    <img src="./assets/hero-banner-zh.svg" alt="zero-mistake — 隔离 worktree 校验网关" width="100%" />
  </picture>
</p>

<p align="center">
  <strong>简体中文</strong> · <a href="./README.en.md">English</a>
</p>

<p align="center">
  <a href="https://github.com/kunchenguid/no-mistakes/actions/workflows/release.yml"><img alt="Release" src="https://img.shields.io/github/actions/workflow/status/kunchenguid/no-mistakes/release.yml?style=flat-square&label=release&color=2F6F4E" /></a>
  <a href="https://kunchenguid.github.io/no-mistakes/start-here/installation/"><img alt="Platform" src="https://img.shields.io/badge/platform-macOS%20%7C%20Linux%20%7C%20Windows-52525B?style=flat-square" /></a>
  <a href="./LICENSE"><img alt="License" src="https://img.shields.io/badge/license-MIT-52525B?style=flat-square" /></a>
  <a href="https://x.com/kunchenguid"><img alt="X" src="https://img.shields.io/badge/X-@kunchenguid-27272A?style=flat-square" /></a>
  <a href="https://discord.gg/Wsy2NpnZDu"><img alt="Discord" src="https://img.shields.io/discord/1439901831038763092?style=flat-square&label=discord&color=52525B" /></a>
</p>

> [!NOTE]
> **项目说明与开源协议声明（MIT License）**
> 本仓库（`zero-mistake`）是基于上游开源项目 [`kunchenguid/no-mistakes`](https://github.com/kunchenguid/no-mistakes) 整理的方便上手打包版，配合视频教程《像工程师一样维护项目》快速体验：在隔离 worktree 中进行跨模型独立对抗性 Review 与自动化验证网关（英文文档见 [README.en.md](./README.en.md)）。
> 本仓库完整保留上游全部源码与原始 [LICENSE](./LICENSE)（MIT License, Copyright (c) 2026 Kun Chen），未对核心实现做功能修改，特此向原作者致谢。

---

`no-mistakes` 在你真实的远端前面放了一个本地 Git 代理。
把分支推给 `no-mistakes` 而不是 `origin`，它会拉起一个用完即弃的隔离 worktree，跑完一条 AI 驱动的校验流水线，**只有每一项检查都通过后**才把分支转发到配置的推送目标，并自动开出一个干净的 PR。

<p align="center">
  <img src="./demo.gif" alt="no-mistakes 运行演示" width="840" />
</p>

| 特性 | 说明 |
| :--- | :--- |
| **不阻塞** | 流水线在隔离的 worktree 中运行，不打断当前工作区的开发。 |
| **不挑 Agent** | 支持 `claude`、`codex`、`grok`、`rovodev`、`opencode`、`pi`、`copilot`、`antigravity`，也可通过 `acpx` 接入 `cursor` / `devin` / `acp:<target>`，并支持有序 fallback；每个关卡均需配置可运行的流水线 agent。 |
| **Agent 原生** | `/no-mistakes` 既能让编码 agent 完成任务后再过网关，也能直接校验已提交的工作：自动跑流水线、应用安全修复，其余升级给你拍板。 |
| **人始终说了算** | 自动修复还是逐条审查 findings，决定权始终在你手里。 |
| **默认就是干净 PR** | 推送、开 PR、盯守 CI、自动修复失败，一气呵成。 |

完整文档：<https://kunchenguid.github.io/no-mistakes/>

---

## 工作原理

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/pipeline-flow-zh-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/pipeline-flow-zh.svg" />
    <img src="./assets/pipeline-flow-zh.svg" alt="no-mistakes 隔离 worktree 校验流水线流程图" width="100%" />
  </picture>
</p>

每一步要么自行通过，要么停下来给出一条 **finding** 交由你处理。
安全、机械性的修复会自动应用；任何涉及你**意图**的改动，都会升级给你来 **approve（批准）**、**fix（修复）** 或 **skip（跳过）**。
在所有本地关卡全部变绿之前，初始改动不会到达配置的推送目标。

当 CI 本身失败时，流水线会自动修复并通过同一条受保护的 force-push 路径发布——但前提是能够证明该修复建立在你已审查过的提交之上。若无法证明，修复会先回到 Review 阶段再发布，避免无关历史覆盖已审提交；合并冲突修复会改写历史，因此始终走这条更安全的路径。
如果你希望**每一次** CI 修复都必须重新经过完整审查，可设置 [`ci.revalidate_repairs: true`](https://kunchenguid.github.io/no-mistakes/reference/repo-config/#cirevalidate_repairs)（代价是每次修复 CI 时对改动再跑一遍完整流程）。

---

## 安装

```sh
curl -fsSL https://raw.githubusercontent.com/kunchenguid/no-mistakes/main/docs/install.sh | sh
```

Windows、Go install、Nix 以及从源码构建的说明，见[安装指南](https://kunchenguid.github.io/no-mistakes/start-here/installation/)。

---

## 快速上手

```sh
$ no-mistakes init
  ✓ Gate initialized

    repo  /Users/you/src/my-repo
    gate  no-mistakes → /Users/you/.no-mistakes/repos/abc123def456.git
  remote  git@github.com:you/my-repo.git
   skill  /no-mistakes installed for agents at user level

  Push through the gate with:
  git push no-mistakes <branch>

$ git checkout my-branch

# 在分支里正常开发……

$ git push no-mistakes
  * Pipeline started

  Run no-mistakes to review.

$ no-mistakes
# 打开当前运行的 TUI
```

如果是给 GitHub fork 仓库做贡献，保持 `origin` 指向父仓库，并用 `no-mistakes init --fork-url <your-fork-url>` 初始化。

在 TUI 中你可以逐条处理 **finding**：**auto-fix** 类会自动替你应用（或由你 approve 放行），**ask-user** 类需要你结合意图判断，选择 approve、fix 或 skip。
每项检查变绿后，网关会将分支转发到配置的推送目标并替你开好 PR，无需手动执行 `git push origin`，也无需手写 PR 正文。
如果希望让编码 agent 无头驱动同一套流程，直接使用 `/no-mistakes`（见下文）。

---

## 触发网关的三种方式

每一处改动都会走同一条校验流水线。改动就绪时，选择最顺手的入口即可：

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/entry-modes-zh-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/entry-modes-zh.svg" />
    <img src="./assets/entry-modes-zh.svg" alt="触发 no-mistakes 网关的三种方式" width="100%" />
  </picture>
</p>

- **`git push no-mistakes`** — 显式 Git 路径。把已提交的分支推向本地网关 remote，而不是 `origin`。
- **`no-mistakes`** — 交互终端 TUI。改完代码直接运行（无需先提交），向导会带你建分支、提交并推过网关，随后挂载到本次运行。使用 `no-mistakes -y` 可自动完成以上全部步骤。
- **`/no-mistakes`** — Agent Skill。用 `/no-mistakes <task>` 让编码 agent 完成任务并过网关，或直接输入 `/no-mistakes` 为已提交的工作过网关。它会跑完流水线、应用安全修复，并在需要人工拍板的地方停下来向你确认。

`no-mistakes init` 会自动为 Claude Code 及其他 agent 安装 `/no-mistakes` skill。其底层驱动的是 `no-mistakes axi` —— 同一套审批流程的非交互式 TOON 接口。

完整的首次运行走查见[快速上手文档](https://kunchenguid.github.io/no-mistakes/start-here/quick-start/)。

---

## 本地开发

```sh
make build       # 构建 bin/no-mistakes（带版本信息）
make test        # 运行 go test -race ./...（不含 e2e 套件）
make e2e         # 运行打了标签的端到端 agent 旅程套件
make e2e-record  # agent 协议格式变化时，重新录制 e2e fixtures
make lint        # 检查生成的 skill 与 Windows 资源漂移，并运行 go vet ./...
make skill       # 重新生成已提交的 no-mistakes skill 文件
make fmt         # 运行 gofmt -w .
make demo        # 重新生成 demo.gif 和 demo.mp4（需要 vhs 和 ffmpeg）
make docs        # 在 docs/dist 构建 Astro 文档站
```

完整 target 列表见 [Makefile](./Makefile)。

> `make e2e-record` 会调用真实的 `claude`、`codex`、`opencode` 和 `antigravity` CLI 覆盖 `internal/e2e/fixtures/`，会消耗真实 API 额度，提交前请仔细审查。

---

## Star 历史

<a href="https://www.star-history.com/?repos=kunchenguid%2Fno-mistakes&type=date&legend=top-left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=kunchenguid/no-mistakes&type=date&theme=dark&legend=top-left" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=kunchenguid/no-mistakes&type=date&legend=top-left" />
    <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=kunchenguid/no-mistakes&type=date&legend=top-left" />
  </picture>
</a>
