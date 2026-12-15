# Ubuntu使用GNOME钥匙环管理密钥

----

# 原理--GNOME钥匙环

GNOME 钥匙环由 `gnome-keyring-daemon` 提供服务，在用户会话中注册 D-Bus 名称 `org.freedesktop.secrets`。所有支持 Secret Service 规范的程序（Chrome、VS Code、NetworkManager、GNOME Online Accounts 等）都通过这个接口存取凭据。

加密后的数据库位于：

```bash
~/.local/share/keyrings/login.keyring
```

钥匙环本身由一个**主密码**（通常是登录密码）保护。会话登录后钥匙环自动解锁，同一用户会话内的程序可以直接读取；锁屏后钥匙环被锁定，下次读取需要重新解锁。

----

# 检查环境

- 一般 Ubuntu 桌面环境都是正常的：GNOME 钥匙环随会话自动启动，`org.freedesktop.secrets` 已注册，`login.keyring` 已创建，可以直接跳到下一节。
- 如果不正常（`secret-tool` 报错或取不到值），见 [附录 A：环境检查](#附录-a环境检查)。

----

# 将密钥写入钥匙环

## 使用secret-tool工具

`secret-tool` 是 libsecret 提供的命令行工具，用于读写 GNOME 钥匙环中的凭据条目。

确认是否安装：

```bash
which secret-tool
```

Ubuntu 桌面版默认不安装，需要手动装：

```bash
sudo apt install -y libsecret-tools
```

## 基本语法

```bash
secret-tool store --label='<显示名称>' <属性1> <值1> <属性2> <值2> ...
```

- `--label`：在 Seahorse（密码和密钥）图形界面里显示的名称，仅用于人类识别，可以使用中文
- 属性键值对：相当于标签索引，后续用同样的键值对查找
- 密码本身从 **stdin** 读取，不通过参数传递，避免出现在进程列表里
- 同一组属性再执行一次 `store` 即为更新，替换为新密码，不产生重复条目

新增与更新密钥的具体操作见 [附录 B：新增与更新密钥](#附录-b新增与更新密钥)。

## 实际操作

```bash
echo -n 'aabbccdd' | secret-tool store \
  --label='COPILOT密钥' \
  service copilot-cli key COPILOT_PROVIDER_API_KEY
```

注意事项：

- `echo -n` 的 `-n` 必须加，否则密码末尾会多一个换行符，很多服务会因此校验失败
- 属性名（`service`、`key`）和值（`copilot-cli`、`COPILOT_PROVIDER_API_KEY`）都可以自定义，但**读取时必须完全一致**
- 执行后会弹出图形对话框，要求输入解锁钥匙环的密码；首次使用时会要求设置

## 验证是否写入成功

```bash
secret-tool lookup service copilot-cli key COPILOT_PROVIDER_API_KEY
```

能输出明文密钥即表示成功。

## 查看完整记录

```bash
secret-tool search --all service copilot-cli
```

会输出条目的 label、创建时间、修改时间等元数据。

----

# 从配置文件中读取

## 原始写法

```bash
# ~/.zshrc
export COPILOT_PROVIDER_API_KEY="aabbccdd"
```

**问题：** 任何能读取该文件的进程、任何备份、任何同步工具都会拿到明文。

## 改造写法

把上面那行**替换**为：

```bash
# Copilot provider API key from GNOME keyring
if command -v secret-tool >/dev/null 2>&1; then
    _copilot_key="$(secret-tool lookup service copilot-cli key COPILOT_PROVIDER_API_KEY 2>/dev/null)"
    [ -n "$_copilot_key" ] && export COPILOT_PROVIDER_API_KEY="$_copilot_key"
    unset _copilot_key
fi
```

逐行解释：

- `command -v secret-tool`：未安装时跳过，避免每条命令都报错
- `2>/dev/null`：钥匙环未解锁或条目不存在时，`secret-tool` 会往 stderr 打印错误，重定向掉以免污染终端
- `[ -n "$_copilot_key" ]`：只有取到非空值才导出，取不到时保持变量未设置
- `unset _copilot_key`：临时变量用完即删，避免残留在环境中被 `env` 看到

## 生效并验证

```bash
source ~/.zshrc
echo $COPILOT_PROVIDER_API_KEY
```

----

# 解锁

| 触发场景             | 行为                                             |
| -------------------- | ------------------------------------------------ |
| 开机首次登录会话     | 读取时弹窗要求输入钥匙环密码，解锁后整个会话有效 |
| 同一个会话内后续读取 | 静默返回，不再弹窗                               |
| 锁屏之后             | GNOME 通常会锁定钥匙环，下次读取需重新解锁       |
| 另一个用户会话       | 完全隔离，无法访问                               |

最终效果是：「登录时授权一次，之后会话内自动放行」，解决密钥静态存储问题。

----

# 常用命令速查

```bash
# 安装
sudo apt install -y libsecret-tools

# 存入（密码从 stdin 读取）
echo -n '<密码>' | secret-tool store --label='<名称>' service <服务名> key <键名>

# 读取
secret-tool lookup service <服务名> key <键名>

# 查找并显示完整信息
secret-tool search --all service <服务名>

# 删除
secret-tool clear service <服务名> key <键名>

# 图形界面查看和编辑
seahorse
```

----

# 注意

1. **钥匙环主密码一旦遗忘，无法恢复**。加密数据库没有后门，只能删除 `login.keyring` 重建，其中所有凭据全部丢失。
2. **在 SSH 会话或 cron 中不可用**。这类环境没有图形会话，钥匙环未解锁，`secret-tool` 会超时或返回空值。定时任务、systemd 服务需改用文件或 `systemd-creds`。
3. **不要把 `secret-tool lookup` 的结果写进 `history`**。直接执行 `secret-tool lookup ...` 没问题（只输出到 stdout），但 `echo $(secret-tool lookup ...)` 这类命令会把明文留在 shell 历史里。
4. **`~/.zshrc` 中的读取是立即执行的**。上述写法在每次启动交互式 shell 时都执行一次 `secret-tool`，如果钥匙环未解锁会触发弹窗。若想让弹窗只在实际使用该变量时才出现，可改为函数惰性求值。
5. **备份时注意 `~/.local/share/keyrings/`** 也应纳入备份范围，否则换机后所有凭据需重新录入。

----

# 附录 A：环境检查

### 确认守护进程在运行

```bash
pgrep -af gnome-keyring
```

输出示例：

```
12345 /usr/bin/gnome-keyring-daemon --foreground --components=pkcs11,secrets --control-directory=/run/user/<UID>/keyring
```

注意 `--components` 里必须包含 `secrets`，否则没有 Secret Service 接口。

### 确认 D-Bus 服务已注册

```bash
busctl --user list | grep -i secret
```

期望看到两行：

```
org.freedesktop.impl.portal.Secret    ...
org.freedesktop.secrets               12345 gnome-keyring-d ...
```

### 确认钥匙环文件存在

```bash
ls -la ~/.local/share/keyrings/
```

```
-rw------- 1 user user 1234  1月  1 00:00 login.keyring
```

`login.keyring` 就是默认钥匙环。

----

# 附录 B：新增与更新密钥

新增与更新使用同一个命令，区别只在于属性键值对是否已存在。

## 新增

属性组合不存在时，`store` 创建新条目：

```bash
echo -n '<密码>' | secret-tool store \
  --label='<显示名称>' \
  service <服务名> key <键名>
```

完成后可用 `secret-tool search --all service <服务名>` 确认条目已出现。

## 更新

### 命令行覆盖

对已存在的属性组合再执行一次 `store`，直接覆盖为新密码，条目本身不重建：

```bash
echo -n '<新密码>' | secret-tool store \
  --label='<显示名称>' \
  service <服务名> key <键名>
```

`--label` 可省略，省略后条目原有说明保持不变。

### 图形界面编辑

```bash
seahorse
```

在「密码和密钥」中找到对应条目（列表里显示的是 `--label` 的内容），双击展开「密码」字段修改。

区分条目的依据是 `service` 和 `key` 两个属性，不是 `label`。若误操作成新建条目，属性对不上，`lookup` 仍取不到新值。

### 先删除再写入

```bash
secret-tool clear service <服务名> key <键名>
echo -n '<新密码>' | secret-tool store --label='<显示名称>' service <服务名> key <键名>
```

`clear` 对不存在的条目不会报错，可放心执行；但它不提示确认，误删即丢失原值。

## 生效范围

改动只落在钥匙环里。已在运行的程序进程仍持有旧值，需重启该程序让它重新读取。

程序若通过 `~/.zshrc` 里的 `secret-tool lookup` 取值，还需新开终端或重启启动它的程序，因为 `export` 只在 shell 启动时执行一次。
