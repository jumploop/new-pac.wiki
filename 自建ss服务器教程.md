## 自建 SS/SSR 服务器教程

> **更新时间**：2026年4月16日

自建 SS/SSR 很简单，整个教程分三步：

| 步骤 | 内容 |
| --- | --- |
| 第一步 | [购买 VPS 服务器](#-第一步购买-vps-服务器) |
| 第二步 | [连接服务器并一键部署 SS/SSR](#-第二步连接服务器并一键部署) |
| 第三步 | [一键加速 VPS 服务器](#-第三步一键加速-vps-服务器)（五合一 TCP 加速脚本） |

**快速跳转**：[购买 VPS](#-第一步购买-vps-服务器) · [连接服务器](#21-windows用-xshell-连接) · [部署脚本](#23-选择部署脚本) · [高阶篇](#-高阶篇) · [加速](#-第三步一键加速-vps-服务器) · [客户端下载](#-客户端下载) · [客户端使用](#-客户端使用方法) · [常见问题](#-常见问题)

***

### 🛒 第一步：购买 VPS 服务器

VPS 服务器要选国外的，首选国际知名的 Vultr：速度不错、稳定且性价比高，按小时计费，能够随时开通和删除服务器，新服务器就是新 IP。

| 项目 | 说明 |
| --- | --- |
| 注册地址 | [https://www.vultr.com/?ref=7048874](https://www.vultr.com/?ref=7048874) |
| 价格 | 最低 2.5 美元/月（只有 IPv6，建议选 3.5 美元及以上） |
| 服务器位置 | 全球 32 个，包括洛杉矶、韩国、新加坡、日本、德国、荷兰等 |
| 付款方式 | 支付宝、PayPal |

<a href="https://www.vultr.com/?ref=7048874"><img src="https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/vultr_728x90.png" width="728" height="90"></a>

> 💡 **提示**：网站是英文界面，现在的浏览器都有网页翻译功能，点鼠标右键选择「翻译成中文」即可。

> ⚠️ **注意**：2.5 美元套餐只提供 IPv6 地址，一般的电脑用不了，建议选择 3.5 美元及以上的套餐。

**计费方式**：Vultr 按小时计费，比如 5 美元/月的服务器，每小时收费 5 ÷ 30 ÷ 24 ≈ 0.0069 美元，自动从账户余额中扣除，只要保证账户有钱即可。账户余额可以在充值页面（Make a payment）查看。

**换 IP 很方便**：如果部署的服务器实测速度不理想，可以把它删除（Destroy），换个地区重新开一台。新服务器就是新 IP，所以 IP 被墙时这个方法很有用。为了保证新 IP 和旧 IP 不一样，要 **先开新服务器，开好后再删除旧服务器**。

#### 1. 注册与充值

注册并通过邮件激活账号，充值后即可购买服务器。充值方式可选支付宝或 PayPal（[PayPal](https://www.paypal.com) 是国际知名的第三方支付服务商，注册账号并绑定银行卡（包括信用卡）即可购买国外商品）。

**第 1 步**：依次点击 Dashboard → Personal Org → Make a payment：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/vultr2026-12.PNG)

**第 2 步**：充值方式可以选择 Alipay（支付宝）或者其他方式：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/vultr2026-11.PNG)

#### 2. 开通服务器

Vultr 改版后的最新开通步骤如下：

**第 1 步**：点击网页左下角的 Quick Deploy 图标：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/vultr2026-1.PNG)

**第 2 步**：点击 Instances：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/vultr2026-2.PNG)

**第 3 步**：服务器类型选择 Shared CPU，再选择服务器位置（不同位置的速度会有所不同）：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/vultr2026-3.PNG)

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/vultr2026-4.PNG)

**第 4 步**：选择服务器套餐。不同位置的最低价格不同，一般纽约等位置最便宜，有 3.5 美元/月的，可根据自己的需求选择。推荐洛杉矶服务器，延迟较低且比较稳定。注意：2.5 美元/月的套餐只有 IPv6，没有 IPv4。

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/2025vultr-2.png)

**第 5 步**：关闭自动备份 Auto Backups（每月收费 1 美元，关掉可以省 1 美元）：点击它，勾选 I understand the risk，然后点击 Disable Auto Backups。接着点击「Configure」进入下一步：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/2025vultr-3.png)

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/2025vultr-4.png)

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/2025vultr-5.png)

**第 6 步**：点击系统名字会弹出具体版本，推荐 **Debian 12**（截图中选的是 Debian 11，它已于 2026年8月31日停止安全更新，新服务器不建议再用）：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/2025vultr-6.png)

**第 7 步**：最后点击「Deploy」开始部署，等 3～5 分钟就差不多了：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/2025vultr-8.png)

#### 3. 查看服务器 IP 和密码

> 📌 完成购买后，找到服务器 IP 和系统密码记下来，部署服务器时需要用到。

**第 1 步**：点击 Compute → Instances，就可以看到已购买的服务器列表：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/vultr2026-5.PNG)

**第 2 步**：在服务器的最右边点击三个点，再点击 Server Details，就可以看到该服务器的详细信息：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/v10.jpg)

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/v11.jpg)

**第 3 步**：服务器 IP 和系统密码都可以看到并能复制：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/vultr2026-6.PNG)

#### 4. 删除服务器

> ⚠️ **注意**：删除服务器时，先开新的服务器，再删除旧服务器，这样可以保证新服务器的 IP 与旧 IP 不同。

**第 1 步**：点击服务器右边的三个点 → Server Destroy：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/PAC/ss/de2.PNG)

**第 2 步**：勾选 Yes, destroy this server，然后确认删除：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/PAC/ss/de5.png)

***

### 🔌 第二步：连接服务器并一键部署

购买服务器后需要部署一下。服务器远在国外，需要用 SSH 软件远程登录后再部署。

#### 2.1 Windows：用 Xshell 连接

| 版本 | 下载 |
| --- | --- |
| Xshell 5 | [国外云盘1下载](https://download.574981.xyz/Xshell_setup_wm.exe) · [国外云盘2下载](https://d.dtku35.xyz/Xshell_setup_wm.exe) |
| Xshell 7 及以上 | [Xshell 中文官方网站](https://www.xshell.com/zh/free-for-home-school)（家庭/学校免费版） |

> ⚠️ **注意**：如果使用 Xshell 5 的过程中提示「找不到匹配的 host key 算法」，下载 Xshell 7 等更高版本即可解决。

**第 1 步**：安装后打开软件，点击「文件 → 新建」：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/PAC/xshell11.png)

**第 2 步**：名称随便取，主机填你的服务器 IP：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/PAC/xshell12.png)

**第 3 步**：连接服务器时，软件会先后提醒你输入用户名和密码。用户名默认都是 `root`，密码是你购买的服务器的系统密码：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/PAC/xshell13.png)

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/PAC/xshell14.png)

**第 4 步**：连接成功后会出现下图所示的界面，之后就可以复制粘贴代码部署了：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/PAC/ss/xshell2.png)

> ⚠️ **连不上怎么办**：如果 Xshell 连不上服务器，没有弹出输入用户名和密码的窗口，说明你开到的 IP 是被墙的 IP。遇到这种情况，重新开新的服务器，直到能用 Xshell 连上为止，耐心点哦！如果同一个地区开了多台服务器还是不行，可以换其他地区。

> 💡 **不想装 Xshell**：Windows 10/11 自带 SSH。按 `Win + R`，输入 `cmd` 回车，然后输入 `ssh root@你的服务器IP` 回车，首次连接提示 `yes/no` 时输入 `yes`，再输入密码即可登录（输入密码时屏幕上不会显示）。

#### 2.2 Mac：用自带终端连接

Mac 无需下载 Xshell，系统可以直接连接 VPS。打开「终端（Terminal）」，输入下面的命令（把 `43.45.43.21` 换成你的服务器 IP）：

```bash
ssh root@43.45.43.21
```

首次连接提示 `yes/no` 时输入 `yes`，之后输入密码就可以登录了（输入密码的时候屏幕上不会有显示）。

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/Mac.png)

如果不能用 Mac 自带的终端连接，可以网上搜「Mac 连接 SSH 的软件」，用软件连接 VPS 服务器，具体操作参考上面的 Xshell。Mac 成功连接 VPS 后，剩下的操作和 Windows 一样。

#### 2.3 选择部署脚本

| 脚本 | 适合 | 支持系统 | 管理命令 |
| --- | --- | --- | --- |
| [SSR 脚本（推荐）](#24-ssr-脚本推荐) | 新装 SSR，自带 BBR + TFO 加速 | Debian 9–13、Ubuntu 18.04–25.04 | `bash ssr-plus.sh` |
| [SSR 备用脚本](#25-ssr-备用脚本高并发修复版) | 用户多、高并发；旧版 Toyo 脚本升级 | Debian 8–13、Ubuntu 16.04–24.04、CentOS 7、Rocky / AlmaLinux / RHEL 8–10 | `bash ssr.sh` |
| [SS 脚本](#26-ss-脚本) | 搭建 SS 账号 | Debian、Ubuntu、CentOS | `bash ss-go.sh` |

> 💡 推荐 Debian / Ubuntu 系统。两个 SSR 脚本二选一，同一台服务器不要重复安装；换脚本前，先用原脚本菜单里的「卸载」功能卸载。

**推荐参数**（有利于突破网络封锁）：

| 类型 | 加密方式 | 协议 | 混淆 |
| --- | --- | --- | --- |
| SSR 组合 1 | aes-256-cfb | origin | tls1.2_ticket_auth |
| SSR 组合 2 | chacha20-ietf | auth_chain_a | plain |
| SS | aes-256-gcm | — | — |

> 💡 **复制命令的方法**：用鼠标右键复制整个命令（整个代码一起复制，而不是分段哦！），然后在 Xshell 窗口里点鼠标右键粘贴进去（Ctrl+C 和 Ctrl+V 无效），接着按回车键，脚本会自动安装。

> ⚠️ 如果输入安装命令后提示 `wget: command not found`，说明服务器系统没有自带 wget，先安装 wget：
>
> - Debian / Ubuntu：`apt-get install -y wget`
> - CentOS：`yum install -y wget`

#### 2.4 SSR 脚本（推荐）

脚本地址：[Alvin9999-newpac/SSR-Plus](https://github.com/Alvin9999-newpac/SSR-Plus)

```bash
wget -O ssr-plus.sh https://raw.githubusercontent.com/Alvin9999-newpac/SSR-Plus/main/ssr-plus.sh && chmod +x ssr-plus.sh && bash ssr-plus.sh
```

安装完成后，以后只需要运行快捷管理命令 `bash ssr-plus.sh`，就会出现下图的界面进行设置。

**第 1 步**：输入数字 1 安装 SSR：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/2025-ssr1.png)

**第 2 步**：端口、密码、加密方式、协议、混淆，可以全部直接回车，也可以自己输入或选择想要的：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/2025-ssr2.png)

**第 3 步**：搭建好后，会生成 SSR 账号信息以及 SSR 链接：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/2025-ssr3.png)

**第 4 步**：Debian / Ubuntu 系统可以输入数字 8 启动 BBR + TCP Fast Open 加速，这样就不用再单独部署第三步的 BBR 加速脚本：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/2025-ssr4.png)

以后输入数字 9 可以检查并更新脚本：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/2025-ssr5.png)

#### 2.5 SSR 备用脚本（高并发修复版）

脚本地址：[Alvin9999-newpac/shadowsocksr](https://github.com/Alvin9999-newpac/shadowsocksr)

基于 Toyo 原版 SSR 脚本修改，修复了用户多时 TCP 端口大量丢包等问题，支持多进程（按 CPU 核数自动开启），不依赖 Docker。协议、加密、混淆的格式没有变，客户端不用改。适合多人共用的服务器，也适合已经用 Toyo 原版 `ssr.sh` 装过 SSR、想直接升级的服务器。

```bash
wget -N --no-check-certificate https://raw.githubusercontent.com/Alvin9999-newpac/shadowsocksr/manyuser/ssr.sh && chmod +x ssr.sh && bash ssr.sh
```

安装完成后，快捷管理命令为：`bash ssr.sh`

| 情况 | 操作 |
| --- | --- |
| 新装 | 运行上面的命令，输入数字 1 安装 ShadowsocksR |
| 已用 Toyo 原版 ssr.sh 安装过 | 运行上面的命令换成本脚本，再输入数字 2 更新 ShadowsocksR（旧版本会自动备份） |
| 查看账号信息 | 输入数字 5 |
| 升级脚本 | 输入数字 15 |

> 💡 用备用脚本的，加速请按[第三步](#-第三步一键加速-vps-服务器)操作。多进程、内核参数等进阶设置见[项目说明](https://github.com/Alvin9999-newpac/shadowsocksr)。

#### 2.6 SS 脚本

SS 脚本没有单独做图文教程，参考上面 SSR 脚本的图文说明摸索下就会了。

```bash
wget -N --no-check-certificate https://raw.githubusercontent.com/ToyoDAdoubiBackup/doubi/master/ss-go.sh && chmod +x ss-go.sh && bash ss-go.sh
```

安装完成后，快捷管理命令为：`bash ss-go.sh`

> 💡 安装时加密方式默认是 chacha20-ietf-poly1305，想用推荐的 aes-256-gcm，在选择加密方式时输入数字 11。

***

### 🧗 高阶篇

当封锁特别厉害的时候，常规的 SS/SSR 配置可能已经无法满足需求：

- **SSR 节点**：可以搭建 SSR + TLS + Caddy，需要购买域名，参考[域名购买及设置教程](https://github.com/Alvin9999-newpac/fanqiang/wiki/%E5%9F%9F%E5%90%8D%E8%B4%AD%E4%B9%B0%E6%95%99%E7%A8%8B)（有免费域名）。
- **SS 节点**：推荐 SS + 插件，比如 v2ray 插件模式下的 SS + WebSocket，这个配置不用域名就可以搭建。

用一键搭建工具 ProxySU 来搭建即可，傻瓜式，很方便：[一键搭建工具 ProxySU 使用教程](https://github.com/Alvin9999-newpac/fanqiang/wiki/%E4%B8%80%E9%94%AE%E6%90%AD%E5%BB%BA%E7%A7%91%E5%AD%A6%E4%B8%8A%E7%BD%91%E5%B7%A5%E5%85%B7ProxySU)

示意图：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/ssimage/ssrtls.PNG)

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/ssimage/ss-plugin2.png)

***

### ⚡ 第三步：一键加速 VPS 服务器

五合一的 TCP 网络加速脚本，包括 BBR 原版（首选）、BBR Plus、BBR 魔改版、暴力 BBR 魔改版、LotServer（锐速）。可用于 KVM / Xen 架构，不兼容 OpenVZ（OVZ）。支持 CentOS 6+ / Debian 7+ / Ubuntu 14+，BBR 魔改版不支持 Debian 8。

> 👉 **强烈推荐使用 BBR 原版加速**：最稳定——谷歌官方维护，速度不错；最省心——Debian 9+ / Ubuntu 18.04+ 系统无需更换内核；最安全——避免因魔改内核导致 VPS 无法启动。

> ⚠️ 其他版本（BBR Plus / 魔改 / 暴力魔改 / 锐速）需要更换或指定内核，风险较高，不推荐新手使用。

> 💡 已经在 SSR 脚本（SSR-Plus）里输入数字 8 启用过加速的，可以跳过这一步。

```bash
wget -N --no-check-certificate "https://raw.githubusercontent.com/chiakge/Linux-NetSpeed/master/tcp.sh"
chmod +x tcp.sh
./tcp.sh
```

提示 `wget: command not found` 的，先按[上面的方法](#23-选择部署脚本)安装 wget。安装完成后，脚本管理命令为：`./tcp.sh`

| 系统 | 操作 |
| --- | --- |
| Debian / Ubuntu | 不用安装内核，直接输入数字 4 启动 BBR 原版加速 |
| CentOS | 先输入数字 1 安装内核，**重启服务器** 后再输入数字 4 启动 BBR 原版加速（CentOS 已停止维护，新服务器建议用 Debian / Ubuntu） |

以安装 **BBR 原版加速** 为例：

**第 1 步**：运行加速脚本，输入数字 4：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/2025-bbr-1.png)

**第 2 步**：提示「BBR启动成功」：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/2025-bbr-2.png)

**第 3 步**：再输入 `./tcp.sh` 查看，当前状态显示「BBR启动成功」即完成：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/2025-bbr-3.png)

如果想换一个加速，先输入数字 9 卸载全部加速，再进行操作。

> ⚠️ **注意**：其他第三方内核可能与系统不兼容，安装后有概率导致 **VPS 无法正常启动**，因此 **不推荐**。如果 VPS 无法正常启动，需要重装系统或者开新服务器。

> ⚠️ **注意**：如果在安装内核环节出现下图，请选择 **NO**：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/vultr/newbbr6.jpg)

***

### 💻 客户端下载

> ⚠️ **注意**：电脑第一次使用 SSR/SS 客户端时，如果提示需要安装 .NET Framework 4.0，网上搜一下安装即可。它是 SSR/SS 客户端的运行库，没有它客户端无法正常运行（有的电脑系统自带）。

| 平台 | 客户端 | 下载 |
| --- | --- | --- |
| Windows | SSR 客户端 | [GitHub 最新版下载](https://github.com/shadowsocksr-backup/shadowsocksr-csharp/releases) |
| Windows | SS 客户端 | [GitHub 最新版下载](https://github.com/shadowsocks/shadowsocks-windows/releases) |
| Mac | SSR 客户端 | [GitHub 最新版下载](https://github.com/shadowsocksr-backup/ShadowsocksX-NG/releases) |
| Linux | Shadowsocks-Qt5 | [下载地址](https://d2.freessr2.xyz/Shadowsocks-Qt5-x86_64-v3.0.1.AppImage) |
| 安卓 | SSR 客户端 | [GitHub 最新版下载](https://github.com/shadowsocksr-backup/shadowsocksr-android/releases) |
| iOS | — | [没有美区 Apple ID 的翻墙教程](https://github.com/Alvin9999-newpac/fanqiang/wiki/%E8%8B%B9%E6%9E%9C%E6%89%8B%E6%9C%BA%E7%BF%BB%E5%A2%99%E8%BD%AF%E4%BB%B6) · [iOS 注册美区 Apple ID 教程](https://github.com/Alvin9999-newpac/fanqiang/wiki/iOS%E6%B3%A8%E5%86%8C%E7%BE%8E%E5%8C%BAApple-ID%E6%95%99%E7%A8%8B) |

***

### 📖 客户端使用方法

有了账号后，打开 SSR 客户端填上信息。这里以 Windows 版 SSR 客户端为例：

**第 1 步**：在对应的位置，填上服务器 IP、服务器端口、密码、加密方式、协议和混淆：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/13.png)

**第 2 步**：启动 SSR 客户端后，右键 SSR 客户端图标，选择第一个「系统代理模式」，在 3 个子选项里选择「全局模式」，之后就可以用浏览器翻墙了：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/ssrdl001.jpg)

***

### ❓ 常见问题

#### 1. 搭建的账号之前能用，突然不能用了，怎么解决？

- **IP 被墙**：如果 IP 不能 ping 通，Xshell 也不能直接连接 VPS 服务器，说明 IP 被墙了，需要换 IP。Vultr 开通和删除服务器非常方便，新服务器即新 IP。为了保证新 IP 和旧 IP 不一样，先开新服务器、出现 IP 后再删旧服务器。其他大多数 VPS 服务商换 IP 都要额外收费。
- **端口被封**：如果 IP 能 ping 通，Xshell 也能直接连接 VPS 服务器，说明 IP 没有被墙，多半是端口被封了，优先换端口。测试端口是否正常的网址：`http://port.ping.pe/91.206.93.36:12345`，把 IP 换成你自己的 VPS IP，端口换成 SSR 账号端口，中间是英文冒号。测试结果如果全是绿色，代表端口正常；如果国外是绿色、国内是红色，代表端口被封；如果全是红色，代表服务没有正常启动或者没有搭建成功。
- **试试混淆**：混淆选择 plain 意思是不混淆。有的时期增加混淆有利于突破封锁，有的时期不混淆有利于突破封锁，需要自己尝试。

#### 2. 电脑能用，但手机用不了？

如果手机用的是 SS 客户端，SS 客户端没有填协议和混淆的地方。如果部署时协议和混淆没有选择「兼容原版（SS 版）」，手机就用不了。这时把协议和混淆都设置成兼容原版即可，或者直接将协议设置成 origin、混淆设置成 plain。

#### 3. Vultr 的流量是怎么计算的？

Vultr 是单向流量计算，有的 VPS 服务商是双向流量计算，单向计算对用户更实惠。我们在 VPS 服务器上部署 SSR 服务端，再用 SSR 客户端翻墙，SSR 服务端相当于中转。比如看一个视频消耗 80M 流量，VPS 服务器会产生上传 80M 和下载 80M 流量，Vultr 只计算单向的 80M；如果是双向计算，就会算成 160M。

#### 4. Vultr 怎样申请退款？

Vultr 和其他国外商家一样，用工单的形式联系客服。需要退款时，在后台点击 Support，选择 Open Ticket 新开一个工单，类型选 Billing Question（财务问题），在文本框简单输入退款理由，比如：`Please refund all the balance in my account.` 工单提交后一般很快会确认退款，若干个工作日后退回到你的支付方式（全额退款结束后，账号可能会被删除）。

如果英语不好，但想和客服交流，可以用百度在线翻译，自动中译英、英译中。

#### 5. 想用 SS/SSR 账号玩游戏怎么办？

如果电脑想用搭建的 SS/SSR 账号玩游戏，即实现类似 VPN 的全局代理，可以用 SSTAP，具体方法可以网上搜索。

#### 6. 配置 BBR 加速脚本并重启服务器后，Xshell 无法连接服务器？

遇到这个问题只能把服务器删除，重新搭建一个新的。建议先配置 BBR 加速脚本，再配置 SS/SSR 脚本。

***

📮 有问题可以发邮件至海外邮箱 rebeccalane27@gmail.com