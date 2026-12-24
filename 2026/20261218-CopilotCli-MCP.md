# CopilotCli MCP

## 1. 配置位置

`~/.copilot/mcp-config.json`，定义 MCP 服务器。

## 2. 已配置的 MCP 服务器

| 名称              | 类型  | 启动方式                              | 用途               | 环境变量                                           |
| ----------------- | ----- | ------------------------------------- | ------------------ | -------------------------------------------------- |
| `mcp-atlassian`   | stdio | `mcp-atlassian`                       | Jira / Confluence  | `CONFLUENCE_PERSONAL_TOKEN`、`JIRA_PERSONAL_TOKEN` |
| `mcp-grafana-cn`  | stdio | `uvx mcp-grafana`                     | Grafana            | `GRAFANA_PASSWORD`                                 |
| `mcp-kibana`      | stdio | `uvx kibana-mcp`                      | Kibana / ES        | `KIBANA_PASSWORD`                                  |
| `datagrip`        | http  | `http://127.0.0.1:64402/stream`       | DataGrip 集成      | —                                                  |
| `context7`        | stdio | `npx -y @upstash/context7-mcp@latest` | 库文档检索         | —                                                  |
| `chrome-devtools` | stdio | `npx -y chrome-devtools-mcp@latest`   | 浏览器调试         | —                                                  |
| `idea`            | http  | `http://127.0.0.1:64342/stream`       | JetBrains IDE 集成 | —                                                  |

### 2.1 各项 MCP 详细配置

`~/.copilot/mcp-config.json` 实际内容如下（凭据为 `${VAR}` 占位符，真实值走环境变量）：

````json
{
  "mcpServers": {
    "mcp-atlassian": {
      "tools": [
        "*"
      ],
      "command": "mcp-atlassian",
      "args": [],
      "env": {
        "CONFLUENCE_URL": "https://<confluence-host>/",
        "CONFLUENCE_PERSONAL_TOKEN": "${CONFLUENCE_PERSONAL_TOKEN}",
        "JIRA_URL": "https://<jira-host>/",
        "JIRA_PERSONAL_TOKEN": "${JIRA_PERSONAL_TOKEN}",
        "ALL_PROXY": "",
        "all_proxy": ""
      }
    },
    "mcp-grafana-cn": {
      "command": "uvx",
      "args": [
        "mcp-grafana"
      ],
      "env": {
        "GRAFANA_URL": "https://<grafana-host>",
        "GRAFANA_USERNAME": "readonly",
        "GRAFANA_PASSWORD": "${GRAFANA_PASSWORD}"
      }
    },
    "mcp-kibana": {
      "command": "uvx",
      "args": [
        "kibana-mcp"
      ],
      "env": {
        "KIBANA_URL": "https://<kibana-host>/",
        "KIBANA_USERNAME": "readonly",
        "KIBANA_PASSWORD": "${KIBANA_PASSWORD}"
      }
    },
    "datagrip": {
      "url": "http://127.0.0.1:64402/stream",
      "type": "http"
    },
    "context7": {
      "command": "npx",
      "args": [
        "-y",
        "@upstash/context7-mcp@latest"
      ]
    },
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "-y",
        "chrome-devtools-mcp@latest"
      ]
    },
    "idea": {
      "url": "http://127.0.0.1:64342/stream",
      "type": "http"
    }
  }
}
````

## 3. 凭据不出现在配置文件中的方式

`env` 的值支持 `${VAR}` 展开，密码等密钥用环境变量占位符，真实值不落盘：

1. 密钥存入 GNOME 钥匙环；
2. `~/.zshrc` 用 `secret-tool lookup` 导出为环境变量；
3. `mcp-config.json` 的 `env` 写 `${VAR}`，CLI 启动子进程时展开。

```bash
export CONFLUENCE_PERSONAL_TOKEN='...'
export JIRA_PERSONAL_TOKEN='...'
export GRAFANA_PASSWORD='...'
export KIBANA_PASSWORD='...'
```

具体操作见 [Ubuntu加密MCP配置中的密钥](20261215-Ubuntu加密MCP配置中的密钥.md)。

## 4. 管理命令

```bash
copilot mcp list        # 列出用户 MCP 与内置 MCP
```

内置 MCP：`computer-use`（默认禁用）、`github-mcp-server`。

## 5. 沙箱导致 MCP 启动失败

### 5.1 问题现象

日志（`~/.copilot/logs/process-*.log`）出现 MCP 连接失败：

```
MCP server connection failed {"server_name":"mcp-atlassian","stderr_detail":"sh: 1: mcp-atlassian: not found"}
MCP server connection failed {"server_name":"context7","stderr_detail":"sh: 1: npx: not found"}
MCP server connection failed {"server_name":"chrome-devtools","stderr_detail":"sh: 1: npx: not found"}
MCP server connection failed {"server_name":"mcp-grafana-cn","raw_error":"JSON-RPC error: -32603: duplicate \"initialize\" received"}
```

### 5.2 根因

`~/.copilot/settings.json` 中 `sandbox.enabled` 与 `sandbox.sandboxMcpServers` 同时为 `true` 时，本地 stdio MCP 服务器也会在沙箱内运行。沙箱文件系统白名单不包含以下目录，导致命令找不到：

- `mcp-atlassian`：符号链接到 `~/.local/share/uv/tools/mcp-atlassian/bin/mcp-atlassian`，沙箱内不可见；
- `npx`：位于 `/opt/nodejs/bin/npx`，其指向的 `/opt/nodejs/lib/node_modules/npm/**` 不可见；
- `mcp-grafana-cn`：`uvx` 可执行但沙箱内启动异常（`duplicate "initialize" received`）。

### 5.3 修复

将 `sandboxMcpServers` 设为 `false`（`sandbox.enabled` 保持不变），MCP 服务器不再受沙箱限制：

```json
"sandbox": {
  "enabled": true,
  "sandboxMcpServers": false,
  "sandboxLspServers": true
}
```

修改后重启 Copilot CLI 会话，用 `/mcp` 或日志确认 MCP 已连接。

**注意**：`sandboxMcpServers` 是全局开关，无按服务器粒度配置；`allowDevToolAccess` 仅放行 PATH 上的工具目录，不覆盖 `npx`/`uvx` 依赖的模块目录。

----

# 关联

- [CopilotCli 全局配置](20261218-CopilotCli-全局配置.md)
- [CopilotCli 沙箱AppArmor修复](20261221-CopilotCli-沙箱AppArmor修复.md)
- [Ubuntu加密MCP配置中的密钥](20261215-Ubuntu加密MCP配置中的密钥.md)
