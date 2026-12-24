# CopilotCli 沙箱在 Ubuntu 24.04 无法启动的 AppArmor 修复

## 1. 问题现象

Copilot CLI 启用命令沙箱后，shell 命令 / hook 无法启动：

```
Cannot start sandboxed command: Bubblewrap cannot start sandboxed commands or services with this policy because its private network is unavailable.
(Bubblewrap: sandbox networking requires unprivileged user and network namespaces,
which did not complete successfully (unshare --user --net exited with exit status: 1).
On Ubuntu 24.04+ this is usually AppArmor's 'kernel.apparmor_restrict_unprivileged_userns=1' ...)
```

环境：Ubuntu 24.04，Copilot CLI 1.0.124，`kernel.apparmor_restrict_unprivileged_userns = 1`。

## 2. 根因分析

- Copilot CLI 在 Linux 上使用 MXC + bubblewrap（`bwrap`）沙箱后端，网络命名空间创建依赖 `unshare --user --net`。
- Ubuntu 24.04 默认 `kernel.apparmor_restrict_unprivileged_userns=1`，未获 AppArmor profile 放行的程序创建 user namespace 时，会被转入受限的 `unprivileged_userns` profile。
- 该受限 profile 拒绝 `capability sys_admin`，dmesg 关键日志：

  ```
  apparmor="DENIED" operation="capable" class="cap" profile="unprivileged_userns"
  comm="unshare" capability=21 capname="sys_admin"
  ```

  创建 network namespace 需要该 capability，故 `unshare --user --net` 退出码 1。
- 只给 `/usr/bin/bwrap` 建 profile 不够：CLI 探测路径直接 exec `/usr/bin/unshare`，AppArmor 按可执行文件路径匹配，未命中 profile 的 `unshare` 仍处于 unconfined 并被转入受限 profile。
- 期间有一次操作失误：`apparmor_parser -r /etc/apparmor.d/unshar` 拼写错误，导致 `unshare` profile 一度未加载。

## 3. 实施的调整

在 `/etc/apparmor.d/` 下新增两个最小权限 profile。

`/etc/apparmor.d/bwrap`：

```
abi <abi/4.0>,
include <tunables/global>

profile bwrap /usr/bin/bwrap flags=(unconfined) {
  userns,
  include if exists <local/bwrap>
}
```

`/etc/apparmor.d/unshare`：

```
abi <abi/4.0>,
include <tunables/global>

profile unshare /usr/bin/unshare flags=(unconfined) {
  userns,
  include if exists <local/unshare>
}
```

加载并确认：

```bash
sudo apparmor_parser -r -W /etc/apparmor.d/bwrap
sudo apparmor_parser -r -W /etc/apparmor.d/unshare
sudo aa-status | grep -E '^ +(bwrap|unshare)$'
```

关键点：**未修改** `kernel.apparmor_restrict_unprivileged_userns`（仍为 1），未使用 `sysctl -w` 全局放开，也未安装 / 修改其他网络依赖。

## 4. 验证结果

- `aa-status` 同时列出 `bwrap`、`unshare`；
- `unshare --user --net true` 返回 0，dmesg 不再出现 `target="unprivileged_userns"` 和 `sys_admin DENIED`；
- `bwrap --ro-bind / / --unshare-user --unshare-net true` 返回 0；
- Copilot CLI 沙箱内命令成功执行。

## 5. 变更影响与安全风险评估

### 5.1 被改变的是什么

没有关闭任何全局安全开关。只是把「创建用户命名空间（userns）」的能力，由「所有未授权程序禁止」改为「仅 `/usr/bin/bwrap` 与 `/usr/bin/unshare` 两个二进制允许」。两者除 `userns` 外仍保持 `unconfined`（系统原本默认即 unconfined，未引入额外限制）。

### 5.2 风险等级

**低到中低，不属于高危漏洞。**

- 影响面仅限本地已登录用户，不改变远程 / 网络攻击面。
- 效果等价于恢复到 Ubuntu 23.10 及以前的默认状态（当时 `kernel.unprivileged_userns_clone=1`，任意本地用户均可创建 userns）。
- 相比 `sysctl -w kernel.apparmor_restrict_unprivileged_userns=0` 的全局放开，本方案作用域精确收敛到两个指定二进制，安全影响小得多。
- 残余风险：userns 常被内核提权漏洞（CVE）用作利用链的一环；本机任意用户可通过上述两个程序创建 userns，该加固项恢复到传统默认水平。

### 5.3 持久性

`/etc/apparmor.d/` 下 profile 由 AppArmor 服务在系统启动时自动加载，重启后仍生效。

### 5.4 建议

- 保持当前最小白名单方案，不建议改为 `sysctl=0`；
- 如出现新的 `DENIED` / `unprivileged_userns` 日志，仅针对对应二进制补充最小 `userns,` profile；
- 若不再需要沙箱，可移除 `/etc/apparmor.d/unshare` 与 `/etc/apparmor.d/bwrap` 并重载 AppArmor，恢复 Ubuntu 24.04 默认严格限制。
