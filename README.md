# mr-preflight

一个用于**提 MR / PR 前拆包与逐个过代码**的 Agent Skill。

在 AI 辅助编码时代，写代码的成本接近于零，但**理解代码**和 **Code Review** 的成本反而成了瓶颈。这个 Skill 用来解决三个最常见的工程痛点：

1. **MR 太大、混杂多种意图**：把纯重构、核心功能、CI 配置和脚本塞进一个几千行的 MR，Reviewer 审不动，作者自己也消化不了。
2. **知道干了什么，但不知道具体怎么实现的**：AI 写完一大坨代码，提 MR 后被 Reviewer 追问实现细节、边界条件和并发风险时答不上来。
3. **自审报告太生硬**：很多 Review Prompt 会一次性输出几千字的填表式审计报告，没有对话感，很难真正帮你把代码吃透。

---

## 工作流

这个 Skill 坚持 **“先拆后讲、一次只聊一个 MR、用极简口令对话推进”** 的节奏：

1. **先定拆分方案（第一轮只做这一步）**
   - 自动读取当前分支变更（存在 `.jj/` 时优先使用 [Jujutsu](https://github.com/jj-vcs/jj)，否则使用 `git`）。
   - 核心逻辑超过 300~400 行或混杂多种意图时，先输出一张极简拆分表（拆成哪几个小 MR、职责、行数、并行还是链式堆叠），停下来等你拍板。
   - 确认拆分支后，主动询问是否给独立的小 MR 分别开带独立 worktree 的新会话（上下文隔离；连续堆叠 MR 从底往上逐个开，避免同步冲突）。

2. **逐个 MR 讲透（每次只讲 1 个 MR）**
   - 将当前小 MR 提炼为 2 ~ 4 个编号核心改动点，每点用 3 ~ 5 行自然语言 + `文件:行号` 讲清三件事：
     - **代码具体在做什么**（真实执行链路，不复述需求）
     - **有什么影响**（上游调用方、共享状态/协议与边界风险）
     - **有没有必要这么做**（是不是最简路径、有没有 AI 顺手多写的冗余/过度防御或潜在坑）
   - 讲完即停，用极简口令推进：
     - `过` / `懂了` → 进入下一个 MR 或生成描述
     - `展开第 X 点` / `第 X 点没懂` → 围绕该点深挖源码与调用链
     - `第 X 点没必要` → 讨论删除或简化这段代码
     - `考我一下` → 抛 1 个最核心的追问，检验是否真正吃透

3. **确认后整理描述 & 同步下游**
   - 贴合目标仓库的 `CONTRIBUTING.md` / PR 模板生成简洁的 MR 描述（Why、核心做法与取舍、影响面、必要时附 Review Guide），并提醒将堆叠链中的下游 MR rebase 到最新分支。

---

## 目录结构

```text
.
├── SKILL.md     # Skill 入口与三步对话式过堂规范
├── README.md
└── LICENSE
```

---

## 安装与使用

将本仓库克隆到对应 Agent 的 Skills 目录即可：

```bash
# Claude Code
git clone https://github.com/2065037421/mr-preflight-skill.git ~/.claude/skills/mr-preflight

# Codex
git clone https://github.com/2065037421/mr-preflight-skill.git ~/.codex/skills/mr-preflight

# Gemini / Antigravity
git clone https://github.com/2065037421/mr-preflight-skill.git ~/.gemini/config/skills/mr-preflight

# Cursor（项目级或全局）
git clone https://github.com/2065037421/mr-preflight-skill.git .cursor/skills/mr-preflight
```

### 推荐搭配全局 `AGENTS.md` 护栏（可选）

如果希望每次准备提 MR 前自动触发，可以在你的全局 `AGENTS.md` / `CLAUDE.md` 中加上两行轻量约定：

```markdown
## 开发与 MR 规范

- 动手修改代码前，先用 3~5 行对齐准备改动的文件、核心思路与关键影响面。
- 代码改动完成、准备提交或发起 MR/PR 前，先用 `mr-preflight` Skill 协助拆分小 MR，并逐个讲清每个 MR 的代码具体在做什么、有什么影响以及有没有必要这么做，确认后再提交；单 MR 核心逻辑改动尽量控制在 300~400 行以内，纯重构与核心功能拆分。
```

### 触发方式

写完代码准备提 MR 时，直接对 Agent 说：

- “把当前分支对比 `origin/main` 的改动整理一下，准备提 MR”
- “跑一下 `mr-preflight`”

---

## License

本项目基于 [MIT License](LICENSE) 开源。
