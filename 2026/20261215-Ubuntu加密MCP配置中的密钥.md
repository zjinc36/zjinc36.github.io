# Ubuntu加密MCP配置中的密钥

----

# 问题

`~/.copilot/mcp-config.json` 里 MCP server 的连接凭据是明文：

```json
{
  "mcpServers": {
    "mcp-kibana": {
      "command": "uvx",
      "args": ["kibana-mcp"],
      "env": {
        "KIBANA_USERNAME": "readonly",
        "KIBANA_PASSWORD": "明文密码"
      }
    }
  }
}
```

目标：磁盘上不出现明文，密钥统一存放在 GNOME 钥匙环，配置文件中只留占位符。

----

# 原理：环境变量 + 占位符展开

```text
GNOME 钥匙环
   │ secret-tool lookup
   ▼
~/.zshrc                       ← 启动 shell 时读取并 export
   │ 继承环境变量
   ▼
Copilot CLI
   │ 展开 env 中的 ${VAR}
   ▼
MCP server 子进程              ← 拿到真实密钥
```

三步：

1. 密钥存入 GNOME 钥匙环；
2. `~/.zshrc` 导出为环境变量，Copilot CLI 从这里继承；
3. `mcp-config.json` 的 `env` 值写成 `${VAR}`，CLI 启动 server 时展开。

Copilot CLI 的 `env` 值**支持 `${VAR}` 展开**，已实测验证。

`secret-tool` 是 GNOME 钥匙环的命令行工具，负责存入与读取密钥。本文只用到两个动作：

- `secret-tool store`：从标准输入读取密钥并存入钥匙环，下文「写入密钥到钥匙环」使用；
- `secret-tool lookup`：按属性从钥匙环取出密钥，下文「在 .zshrc 中导出」使用。

工具的安装、基本语法、属性匹配规则与完整用法，见 [Ubuntu使用GNOME钥匙环管理密钥](20261215-Ubuntu使用GNOME钥匙环管理密钥.md#使用secret-tool工具)。

----

# 备份配置文件

```bash
cp -p ~/.copilot/mcp-config.json ~/.copilot/mcp-config.json.bak.$(date +%Y%m%d%H%M%S)
```

----

# 写入密钥到钥匙环

`secret-tool store` 从标准输入读取密文，因此用 `echo -n` 管道传入，避免末尾换行被当作密码的一部分。

条目属性统一为 `service copilot-cli`，用 `key` 区分，`key` 直接取环境变量名，便于对应：

```bash
echo -n '<confluence token>' | secret-tool store \
  --label='MCP 服务密钥 - Confluence 访问令牌' \
  service copilot-cli key CONFLUENCE_PERSONAL_TOKEN

echo -n '<jira token>' | secret-tool store \
  --label='MCP 服务密钥 - Jira 访问令牌' \
  service copilot-cli key JIRA_PERSONAL_TOKEN

echo -n '<grafana密码>' | secret-tool store \
  --label='MCP 服务密钥 - Grafana 密码' \
  service copilot-cli key GRAFANA_PASSWORD

echo -n '<kibana密码>' | secret-tool store \
  --label='MCP 服务密钥 - Kibana 密码' \
  service copilot-cli key KIBANA_PASSWORD
```

`--label` 是钥匙环管理器（Seahorse 等）里显示的说明，写成中文便于辨认。

验证写入结果，只打印长度、不打印明文：

```bash
for k in CONFLUENCE_PERSONAL_TOKEN JIRA_PERSONAL_TOKEN GRAFANA_PASSWORD KIBANA_PASSWORD; do
  v=$(secret-tool lookup service copilot-cli key "$k")
  [ -n "$v" ] && echo "$k: OK (${#v} 字符)" || echo "$k: 缺失"
done
```

----

# 在 .zshrc 中导出

追加到 `~/.zshrc` 末尾：

```zsh
## 从 GNOME 密钥环获取 MCP 服务密钥，供 mcp-config.json 中的 ${VAR} 使用
if command -v secret-tool >/dev/null 2>&1; then
    export CONFLUENCE_PERSONAL_TOKEN="$(secret-tool lookup service copilot-cli key CONFLUENCE_PERSONAL_TOKEN 2>/dev/null)"
    export JIRA_PERSONAL_TOKEN="$(secret-tool lookup service copilot-cli key JIRA_PERSONAL_TOKEN 2>/dev/null)"
    export GRAFANA_PASSWORD="$(secret-tool lookup service copilot-cli key GRAFANA_PASSWORD 2>/dev/null)"
    export KIBANA_PASSWORD="$(secret-tool lookup service copilot-cli key KIBANA_PASSWORD 2>/dev/null)"
fi
```

要点：

- `command -v secret-tool` 守卫：无钥匙环的环境（如精简容器）跳过，不报错；
- `2>/dev/null`：钥匙环未解锁时 `secret-tool` 会报错，这里降级为空值，不让整个 shell 启动受影响；
- 变量必须 `export`，未导出的 shell 变量不会进入子进程。

验证（在**新**的交互 zsh 中）：

```bash
zsh -i -c 'echo "K=${#KIBANA_PASSWORD} G=${#GRAFANA_PASSWORD} J=${#JIRA_PERSONAL_TOKEN} C=${#CONFLUENCE_PERSONAL_TOKEN}"'
```

预期输出四个非零长度，长度与钥匙环中对应密钥的实际字符数一致。

----

# 修改 mcp-config.json

规则只有一条：把 `env` 里的密钥值替换为 `${变量名}`，其余字段不动。

改造前：

```json
"mcp-kibana": {
  "command": "uvx",
  "args": ["kibana-mcp"],
  "env": {
    "KIBANA_URL": "https://kibana.example.com/",
    "KIBANA_USERNAME": "readonly",
    "KIBANA_PASSWORD": "明文密码"
  }
}
```

改造后：

```json
"mcp-kibana": {
  "command": "uvx",
  "args": ["kibana-mcp"],
  "env": {
    "KIBANA_URL": "https://kibana.example.com/",
    "KIBANA_USERNAME": "readonly",
    "KIBANA_PASSWORD": "${KIBANA_PASSWORD}"
  }
}
```

四个密钥项的替换对照：

| server | 配置键 | 替换为 |
| --- | --- | --- |
| mcp-atlassian | `CONFLUENCE_PERSONAL_TOKEN` | `${CONFLUENCE_PERSONAL_TOKEN}` |
| mcp-atlassian | `JIRA_PERSONAL_TOKEN` | `${JIRA_PERSONAL_TOKEN}` |
| mcp-grafana | `GRAFANA_PASSWORD` | `${GRAFANA_PASSWORD}` |
| mcp-kibana | `KIBANA_PASSWORD` | `${KIBANA_PASSWORD}` |

URL、用户名等非敏感项保持原样。其他不含密钥的 server 无需改动。

收紧密码文件权限：

```bash
chmod 600 ~/.copilot/mcp-config.json
```

校验 JSON 合法性与占位符：

```bash
python3 -c "import json;json.load(open('$HOME/.copilot/mcp-config.json'));print('JSON 合法')"
grep -nE '\$\{[A-Z_]+\}' ~/.copilot/mcp-config.json
```
