# CopilotCli 插件

> 插件自带 Skill、Command 与 Hook，安装插件即同时获得这些能力。

## 1. 已安装插件

| 插件                              | 来源                          | 内容                                          |
| --------------------------------- | ----------------------------- | --------------------------------------------- |
| `superpowers@superpowers-copilot` | `DwainTR/superpowers-copilot` | 14 个 Skill + 1 个 Agent                      |
| `i-have-adhd@i-have-adhd`         | `ayghri/i-have-adhd`          | 1 个 Skill + 1 个 Command + sessionStart Hook |

用途说明：

- `superpowers@superpowers-copilot`：面向软件工程流程的技能集，覆盖头脑风暴、计划编写、TDD、系统化调试、代码审查、分支收尾等，提供一套结构化的开发流程约束。
- `i-have-adhd@i-have-adhd`：面向 ADHD 读者的输出风格，行动优先、多步骤编号、抑制跑题、每轮重述状态、给出具体时间估计、让成果可见。

### 1.1 安装方式

每个插件都按「注册市场 → 安装插件」完成，分别执行：

#### 1.1.1 superpowers

```bash
copilot plugin marketplace add DwainTR/superpowers-copilot
copilot plugin install superpowers@superpowers-copilot
```

#### 1.1.2 i-have-adhd

```bash
copilot plugin marketplace add ayghri/i-have-adhd
copilot plugin install i-have-adhd@i-have-adhd
```

也可以直接按仓库安装（已弃用，推荐用市场方式）：

```bash
copilot plugin install ayghri/i-have-adhd
```

查看已安装 / 已注册：

```bash
copilot plugin list
copilot plugin marketplace list
```

## 2. 市场注册与启用

安装时 Copilot CLI 会自动写入 `settings.json` 的 `extraKnownMarketplaces` 与 `enabledPlugins`：

```json
{
  "extraKnownMarketplaces": {
    "i-have-adhd": {
      "source": { "source": "github", "repo": "ayghri/i-have-adhd" }
    }
  },
  "enabledPlugins": {
    "i-have-adhd@i-have-adhd": true
  }
}
```

启用/禁用插件：

```bash
copilot plugin enable  i-have-adhd@i-have-adhd
copilot plugin disable i-have-adhd@i-have-adhd
```

## 3. 插件自带的 Skill 清单

### superpowers 插件（14 个）

`brainstorming`、`dispatching-parallel-agents`、`executing-plans`、`finishing-a-development-branch`、`receiving-code-review`、`requesting-code-review`、`subagent-driven-development`、`systematic-debugging`、`test-driven-development`、`using-git-worktrees`、`using-superpowers`、`verification-before-completion`、`writing-plans`、`writing-skills`

### i-have-adhd 插件（1 个 Skill + 1 个 Command + 1 个 Hook）

- Skill：`i-have-adhd`（`disable-model-invocation: true`，需手动调用）
- Command：`/i-have-adhd`（会话内启用，持续到说 `stop adhd mode` 或 `normal mode`）
- Hook：`sessionStart` 执行 `node ${PLUGIN_ROOT}/hooks/always-on.mjs`

## 4. 插件 Agent

- `superpowers:code-reviewer`（`agents/code-reviewer.md`）

----

# 关联

- [CopilotCli 全局配置](20261218-CopilotCli-全局配置.md)
- [CopilotCli SKILL](20261218-CopilotCli-SKILL.md)
