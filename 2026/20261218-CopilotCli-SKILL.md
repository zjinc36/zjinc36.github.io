# CopilotCli SKILL

## 1. 如何安装

Skill 安装分为「命令安装」与「手动拷贝」两类。

### 1.1 命令安装

从 GitHub / 仓库安装 Skill，使用 `copilot skill add <source>`（会话内为 `/skill add`）：

```bash
# 从 HTTPS URL 安装单个 SKILL.md
copilot skill add https://raw.githubusercontent.com/mattpocock/skills/main/skills/productivity/grilling/SKILL.md

# 从本地 SKILL.md 文件安装
copilot skill add ./my-skill/SKILL.md

# 从目录注册一组 Skill（把该目录加入设置）
copilot skill add ~/my-custom-skills
```

说明：

- URL / 文件来源会按 `SKILL.md` frontmatter 的 `name` 字段，物化到 `~/.copilot/skills/<name>/SKILL.md`。
- 目录来源是「注册目录」，不复制文件，把该目录加入设置作为自定义 Skill 来源。
- 加 `--project` 时安装到当前项目的 `.github/skills/`，而不是个人目录。

### 1.2 手动拷贝

手动拷贝指把 Skill 直接放到个人目录，Copilot 自动发现：

- 个人级：`~/.copilot/skills/<name>/SKILL.md`（或 `~/.agents/skills/`）
- 项目级：`.github/skills/`、`.agents/skills/`、`.claude/skills/`

步骤：

1. 创建目录 `~/.copilot/skills/<name>/`；
2. 新建 `SKILL.md`，带 frontmatter：

```markdown
---
name: <name>
description: <何时使用该 Skill 的说明>
---

# <name>

<Skill 正文>
```

3. 验证已加载：

```bash
copilot skill list
```

## 2. 已安装列表（常用）

| Skill | 作用 |
| --- | --- |
| `grilling` | 对计划/决策/想法进行严格追问压测 |
| `commit-review-loop` | 提交后审查循环，直到无高/中危问题或达到最大轮数 |

> 每个 Skill 同时也是一个 slash command：`/<name>`（例如 `/grilling`、`/commit-review-loop`）。

### 2.1 具体安装

#### 2.1.1 grilling

来源：`mattpocock/skills`，commit `fe3b143`，路径 `skills/productivity/grilling/SKILL.md`。

```bash
copilot skill add https://raw.githubusercontent.com/mattpocock/skills/fe3b143d813e0d9f0b22531e4e4c5f239745d643/skills/productivity/grilling/SKILL.md
```

安装后文件：`~/.copilot/skills/grilling/SKILL.md`。

#### 2.1.2 commit-review-loop

自建 Skill，直接放到个人目录：

文件：`~/.copilot/skills/commit-review-loop/SKILL.md`

````markdown
---
name: commit-review-loop
description: 提交后审查循环，直到无高/中危问题或达到最大轮数。
user-invocable: true
---

# Commit & Review Loop

## 循环规则
重复以下步骤，直到满足停止条件：

1. **Commit**：将当前变更提交为一次 commit，message 概括本轮修复内容。
2. **Review**：调用 `code-review` 子代理（`task` 工具，`agent_type: "code-review"`），审查范围为**从调用 commit-review-loop 开始的所有代码变更**（即本次循环开始时的基线到当前 HEAD 的全部 diff，含此前各轮提交与工作区改动），每轮都必须完整重审全部范围内代码，不得只审查本轮 commit 的 diff。将基线与当前 HEAD 之间的完整 diff 作为上下文传给子代理，不要手工替代审查。
   - 输出必须按 **高危 / 中危 / 低危** 三级分类。
   - 高危：安全漏洞、崩溃、数据丢失、正确性错误。
   - 中危：逻辑缺陷、边界遗漏、并发风险。
   - 低危：命名、格式、重复代码等机械性问题。
3. **判定**：
   - **高危 = 0 且 中危 = 0** → 立即停止，输出“审查通过”。
   - 否则 → 修复高/中危问题，回到步骤 1。

## 硬性约束
- **MAX_ROUNDS = 10**。达到后强制停止，输出剩余高/中危清单，标记“需人工介入”。
- 单轮内不顺带修低危问题，除非修复成本极低且不影响主流程。
- 每轮结束时输出一行：`LOOP_STATUS: round=N, high=H, medium=M`
````

## 3. 管理命令

```bash
copilot skill list                # 列出所有 Skill
copilot skill add     <source>    # 从文件 / URL / 目录安装
copilot skill remove  <name|目录> # 删除/注销
copilot skill enable  <name>      # 启用
copilot skill disable <name>      # 禁用
```

项目级 Skill 还可通过 `copilot --add-dir <dir>` 加载该目录下的 `.github/skills` 与 `.github/agents`。

----

# 关联

- [CopilotCli 插件](20261218-CopilotCli-插件.md)
- [CopilotCli 全局配置](20261218-CopilotCli-全局配置.md)
