# CopilotCli 全局配置

## 1. settings.json

`~/.copilot/settings.json` 保存插件市场、启用插件、模型与沙箱设置：

```json
{
  "includeCoAuthoredBy": false,
  "model": "auto",
  "extraKnownMarketplaces": {
    "superpowers-copilot": {
      "source": { "source": "github", "repo": "DwainTR/superpowers-copilot" }
    },
    "mattpocock": {
      "source": { "source": "github", "repo": "mattpocock/skills" }
    },
    "i-have-adhd": {
      "source": { "source": "github", "repo": "ayghri/i-have-adhd" }
    }
  },
  "enabledPlugins": {
    "superpowers@superpowers-copilot": true,
    "i-have-adhd@i-have-adhd": true
  },
  "experimental": true,
  "sandbox": {
    "enabled": true,
    "sandboxMcpServers": false,
    "sandboxLspServers": true,
    "allowBypass": true,
    "auth": { "git": true, "gh": true },
    "allowDevToolAccess": true,
    "addCurrentWorkingDirectory": true,
    "userPolicy": {
      "filesystem": {
        "readwritePaths": [],
        "readonlyPaths": [],
        "deniedPaths": [],
        "clearPolicyOnExit": true
      },
      "network": {
        "allowOutbound": true,
        "allowLocalNetwork": true
      },
      "seatbelt": { "keychainAccess": false }
    }
  }
}
```

配置说明：

- `includeCoAuthoredBy`：是否在提交信息中追加 Co-Authored-By，关闭。
- `model`：默认模型，`auto`。
- `extraKnownMarketplaces`：已注册的插件市场，插件从这些市场安装。
- `enabledPlugins`：启用/禁用插件。
- `sandbox`：沙箱开关与策略。已启用（`enabled: true`），允许出网与本地网络；`sandboxMcpServers: false` 让本地 MCP 服务器不受沙箱限制，避免命令找不到而启动失败（见 [CopilotCli MCP](20261218-CopilotCli-MCP.md)）。

## 2. config.json（自动管理）

`~/.copilot/config.json` 由 Copilot CLI 自动维护，一般无需手改，包含：

- `trustedFolders`：已信任的目录列表（信任目录内免确认操作）。
- `loggedInUsers` / `lastLoggedInUser`：GitHub 登录账号。
- `installedPlugins`：已安装插件列表（含版本、来源、缓存路径）。
- `recentModelIds`：近期使用的模型。

## 3. permissions-config.json（目录级审批）

按目录预授权工具操作，避免每次确认：

```json
{
  "locations": {
    "/path/to/project-a": {
      "tool_approvals": [{ "kind": "write" }]
    },
    "/path/to/project-b": {
      "tool_approvals": [
        { "kind": "write" },
        { "kind": "commands", "commandIdentifiers": ["git log", "git merge-base"] }
      ]
    }
  }
}
```

- `kind: write`：允许写入/修改。
- `kind: commands`：允许指定的命令前缀，通过 `commandIdentifiers` 列举。

## 4. 登录

```bash
copilot               # 首次启动按提示登录 GitHub
copilot --version     # 查看版本
```

----

# 关联

- [CopilotCli 插件](20261218-CopilotCli-插件.md)
- [CopilotCli SKILL](20261218-CopilotCli-SKILL.md)
- [CopilotCli copilot-instructions.md](20261218-CopilotCli-copilot-instructions.md)
- [CopilotCli MCP](20261218-CopilotCli-MCP.md)
