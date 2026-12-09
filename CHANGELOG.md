# Changelog

All notable changes to this project will be documented in this file.

## [1.6.1] - 2026-12-09

### Fixed

- **GitHub 地址自适应**：修复 `_detect_gh_raw_base()` 的日志写到 stdout，被 `$(_github_raw_url ...)` 命令替换捕获、混进 URL 的问题。该 bug 导致：
  - 面板安装报 `curl: (3) bad range in URL position 3`（日志里的 `[INFO]` 被 curl 当成 URL glob）
  - 检查更新报「无法获取最新版本信息」（URL 被污染，拉取失败）
  - 现在探测状态信息改写到 stderr（终端仍可见），stdout 只输出干净 URL
- **统一下载**：新增 `_download_raw()` 统一处理 raw 文件下载（自适应地址 + 内容校验），检查更新与面板安装共用；下载失败时打印实际地址与手动命令便于排查

## [1.6.0] - 2026-12-09

### Added

- **NetQuality 网络质量体检**（菜单 16）：集成 [xykt/NetQuality](https://github.com/xykt/NetQuality)（`Net.Check.Place`），涵盖 BGP 信息、本地策略、接入信息、三网 TCP 大包延迟、三网回程路由、国内测速、国际互连七大模块，支持 IPv4/IPv6 双栈与交互模式
- **二次确认机制**：新增 `confirm_danger()`，第一步 `y/N`、第二步必须完整输入 `YES` 才执行，防止误触

### Changed

- **重要功能增加二次确认**：SSH 服务重启、关闭防火墙、x-ui / 3x-ui 安装、Docker 安装、Docker 镜像源更换、1ms 一键换源、脚本更新（手动+自动）、IP 质量体检、NetQuality 体检，共 10 处。轻量交互（如"继续检测其它域名""覆盖密钥对"）保持单次确认

## [1.5.0] - 2026-12-09

### Added

- **启动自动更新**：脚本启动时自动检查 GitHub 最新版本，发现新版本提示并询问是否更新（可跳过，非阻断）。先备份旧版本再下载，校验内容含 `SCRIPT_VERSION` 后才替换，避免把错误页面覆盖进去。管道运行（`bash <(curl ...)`）时优先更新已安装的 `/usr/local/bin/si`
- **GitHub 地址自适应**：`_detect_gh_raw_base()` 探测直连 `raw.githubusercontent.com` 是否可用，自动决定直连或加 `gh-proxy.org` 反代，结果缓存复用。更新检查、si 自安装、面板安装统一走此逻辑，不再硬编码代理
- **x-ui 面板合集**（菜单 10）：改为子菜单，含 `x-ui（yonggekkk/x-ui-yg）` 与 `3x-ui（mhsanaei/3x-ui）` 两个安装项，安装地址按网络环境自适应

### Changed

- **SSH 登录管理**：密钥配置前新增「选择登录用户」（root / ubuntu）。选 ubuntu 时密钥写到 `/home/ubuntu/.ssh` 并 `chown` 给 ubuntu，`PermitRootLogin no` 禁用 root 直登；选 root 时密钥仍在 `/root/.ssh`，`PermitRootLogin prohibit-password`。安全前置检查、drop-in、生效值校验、提示文案同步适配

## [1.4.1] - 2026-12-09

### Fixed

- **SSH 登录管理**：修复 Ubuntu 24.04 上"已关闭密码登录但 `sshd -T` 仍显示 `passwordauthentication yes`"的问题。根因是 `sshd_config` 开头的 `Include /etc/ssh/sshd_config.d/*.conf` 会先加载云镜像自带的 `50-cloud-init.conf`（内含 `PasswordAuthentication yes`），而 OpenSSH 采用「首次出现的值优先」，主配置末尾写的 `no` 被抢先生效的 `yes` 覆盖。现在：
  - 生成 `/etc/ssh/sshd_config.d/00-server-init.conf`（`00-` 前缀排序最前）写入全部安全项
  - 注释掉其它 drop-in 中冲突的认证/端口指令（保留原文便于回滚）
  - 配置生效后用 `sshd -T` 校验实际值，不符则中止并提示排查命令

## [1.4.0] - 2026-12-09

### Added

- **快捷命令 si**：脚本首次以 root 运行时自动安装到 `/usr/local/bin/si`，之后 root 直接执行 `si` 即可再次打开脚本。本地文件方式直接复制，管道运行（`bash <(curl ...)`）从仓库下载；安装内容会校验，失败不阻断主流程。卸载：`rm -f /usr/local/bin/si`

### Changed

- **SSH 登录管理**：调整为先确认 `/root/.ssh/authorized_keys` 存在可用公钥，才关闭密码登录；公钥为空时直接中止，避免 SSH 重启后锁死。同步更新提示文案，明确"密钥登录已启用、密码登录已关闭（仅对 SSH 生效）"

### Docs

- 新增 **关闭密码登录后的 VNC 登录** 说明：澄清 `PasswordAuthentication no` 只作用于 SSH，不影响 VNC；覆盖云控制台 VNC、自建 VNC（`vncpasswd` 独立密码）、SSH 隧道 + VNC 三种场景，并提示不要把 VNC 端口直接暴露公网
- README 新增 `si` 快捷命令用法

## [1.3.1] - 2026-10-22

### Fixed

- **Reality 目标域名检测**：修复缺少 `unzip` 时执行 `apt-get install` 卡住（无任何输出）的问题。原因为未关闭 needrestart/debconf 交互且输出被重定向。现在改为：
  - 优先使用系统已有的 `unzip` / `python3` / `bsdtar` / `busybox` 解压，绝大多数机器无需安装任何包
  - 仅当全部不可用时提示手动安装命令，并询问是否自动安装
  - 自动安装改为非交互模式（`DEBIAN_FRONTEND=noninteractive` + `NEEDRESTART_MODE=a`）并加 `timeout 180` 兜底
- **仓库**：`.gitignore` 补充 `.workbuddy/`，避免本地记忆与内网信息被误提交

## [1.3.0] - 2026-10-22

### Added

- **BBR + FQ 加速**：内嵌 [ylx2016/Linux-NetSpeed](https://github.com/ylx2016/Linux-NetSpeed) 的 `tcpx.sh`（3057 行，md5 `48ce47a1dfdf0aba5299dd7685a31367`），运行时释放到 `/tmp` 执行。支持 BBR / BBRplus / LotServer / 内核更换，解决国内拉取 `raw.githubusercontent.com` 失败导致 BBR 开启不稳定的问题；原「内置快速开启」保留为子菜单第 2 项
- **Reality 目标域名检测**（菜单 14）：集成 [V2RaySSR/RealityChecker](https://github.com/V2RaySSR/RealityChecker)，自动识别架构、下载 release（gh-proxy 优先，失败回退直连），支持单域名 / 批量 / CSV 三种模式
- **IP 质量体检**（菜单 15）：调用 [xykt/IPQuality](https://github.com/xykt/IPQuality)（`IP.Check.Place`），检测 IP 原生性、欺诈评分、流媒体解锁、回程路由等

### Fixed

- **SSH 登录管理（Ubuntu 26.04）**：26.04 默认启用 `ssh.socket` socket 激活，端口由 socket 的 `ListenStream` 决定，原「mask ssh.socket + 重启 ssh.service」做法会报错，且 mask 后重启有失联风险。现改为写入 `/etc/systemd/system/ssh.socket.d/10-server-init-port.conf` 覆盖监听端口，`daemon-reload` 后重启 `ssh.socket`；经典服务模式仍直接重启 `ssh.service`/`sshd.service`
- **SSH 登录管理**：重启后自动用 `ss -tlnp` 校验新端口监听状态，失败时输出 `systemctl status` 诊断信息
- **SSH 登录管理**：改用 `KbdInteractiveAuthentication no`，并清理旧配置中的 `ChallengeResponseAuthentication`（OpenSSH 10 已废弃）

## [1.2.1] - 2026-07-20

### Fixed

- **SSH 登录管理**：修复 Ubuntu 22.04（容器 / 重启后 /run 为 tmpfs 被清空）重启 SSH 时报 `Missing privilege separation directory: /run/sshd` 的问题。新增 `_ensure_sshd_privsep_dir` 函数，在语法检查与重启前自动创建 `/run/sshd`，并在系统无 openssh 自带 tmpfiles 配置时写入 `/etc/tmpfiles.d` 持久化配置，避免重启后复发

## [1.2.0] - 2026-05-08

### Changed

- **全功能**：新增 Debian 系统支持（Debian 11+），原仅支持 Ubuntu
- **APT 换源**：适配 Debian 清华镜像源，自动按系统类型生成对应源配置
- **SSH 登录管理**：SSH 服务名检测改为自动识别（`systemctl list-unit-files`），兼容 Debian
- **中文语言包**：Debian 使用 `locales` 包替代 Ubuntu 专属的 `language-pack-zh-hans`
- **系统检测**：函数重命名为 `detect_os`，`UBUNTU_VERSION`/`UBUNTU_CODENAME` 改为 `OS_VERSION`/`OS_CODENAME`

### Fixed

- 修复所有 `grep -oP` 为 `grep -oE` 或 `grep + sed` 组合，兼容 Debian 环境
- 修复更新检查和脚本下载未使用 `gh-proxy.org` 代理的问题

## [1.1.0] - 2026-05-07

### Fixed

- **脚本框架**：移除 `set -e`，避免命令失败时直接退出脚本
- **版本显示**：修复 `source /etc/os-release` 覆盖脚本 `VERSION` 变量导致版本显示为系统版本的问题（变量重命名为 `SCRIPT_VERSION`）
- **版本检查**：修复更新检查和脚本下载未使用 `gh-proxy.org` 代理导致国内无法访问的问题
- **BBR + FQ 加速**：优化 BBR 检测逻辑，优先检查内置模块支持，兼容 `grep -oP` 不可用的环境
- **SSH 登录管理**：添加公钥前检查是否已存在，避免重复公钥导致 xshell 无法登录
- **SSH 登录管理**：修复 `>=` 运算符在 bash `[[ ]]` 条件表达式中不合法导致的语法错误
- **SSH 登录管理**：修复 Ubuntu 22.04+ 下修改端口后不生效的问题（禁用 `ssh.socket`）


## [1.0.1] - 2026-05-02

### Changed

- **SSH 登录管理**（原"SSH 安全加固"）：
  - 支持自定义 SSH 端口（默认 22，用户可自行输入）
  - 密钥对支持用户手动输入公钥或自动生成
  - 修复 Ubuntu 24.04 下 SSH 重启命令（使用 `ssh` 替代 `sshd`）
- **x-ui 面板安装**：所有安装逻辑已内置到脚本中，不再依赖外部脚本链接

### Added

- **BBR+FQ 加速**：新增独立菜单项，一键启用 BBR 拥塞控制 + FQ 队列调度

## [1.0.0] - 2026-04-30

### Added

- 初始版本发布
- Ubuntu APT 换源（清华源）
- 中文语言包和字体包安装
- SSH 安全加固
- Fail2Ban 安装配置
- UFW 防火墙管理
- Linux 内核参数优化（高性能/均衡/网站/直播/游戏）
- DNS 优化
- 限流自动关机
- x-ui 面板一键安装
- Docker 安装与镜像源配置
- 版本管理与更新
