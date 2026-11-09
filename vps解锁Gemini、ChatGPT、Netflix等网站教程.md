## VPS 解锁 Gemini、ChatGPT、Netflix 等网站教程

> **更新时间**：2026年4月16日

如果你的 VPS 搭建翻墙工具后不能访问 [Gemini](https://gemini.google.com/app)、[ChatGPT](https://chatgpt.com)、[Netflix](https://www.netflix.com) 等网站，比如 Gemini 提示错误、Netflix 无法访问页面：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/gemini0.png)

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/netflix1.png)

（如果访问 YouTube 出现需要登录账号才能观看视频，也可以用此方法解决。）

解锁后访问 Gemini（测试服务器为 [Vultr](https://www.vultr.com/?ref=7048874) 洛杉矶服务器）：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/gemini1.png)

> 💡 **原理**：一般来说，需要原生 IP 才能正常访问这些受限制的网站，但原生 IP 的 VPS 比较难找，而且比较贵，因此我们可以借助 Cloudflare WARP 来实现原生 IP 的功能。如果不想搭建 VPS，也可以考虑原生 IP 的 [V2free 机场](https://github.com/Alvin9999-newpac/fanqiang/wiki/V2free%E6%9C%BA%E5%9C%BA)。

整个教程分两步：

| 步骤 | 内容 |
| --- | --- |
| 第一步 | [购买 VPS 服务器](#-第一步购买-vps-服务器) |
| 第二步 | [连接服务器并一键部署](#-第二步连接服务器并一键部署)，使用 WARP 节点 |

**快速跳转**：[购买 VPS](#-第一步购买-vps-服务器) · [连接服务器](#21-windows用-xshell-连接) · [部署脚本](#23-一键部署-sing-box) · [节点列表](#24-默认部署的节点) · [客户端](#-客户端下载及使用)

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

#### 2.3 一键部署 sing-box

一键安装 sing-box 脚本，开箱即用 **20 个节点（直连 10 + WARP 10）**，**解锁网站请使用其中 10 个 WARP 节点**，含端口一键切换、BBR 加速、分享链接导出、订阅链接等功能。脚本地址：[Alvin9999-newpac/Sing-Box-Plus](https://github.com/Alvin9999-newpac/Sing-Box-Plus)

- **支持系统**：Debian 11+、Ubuntu 20.04+、CentOS Stream 9+、Rocky 9+、AlmaLinux 9+、Fedora 38+（新服务器推荐 Debian 12）
- **测试环境**：已在 [Vultr](https://www.vultr.com/?ref=7048874) 上测试通过
- **管理命令**：`bash sing-box-plus.sh`

安装命令（两条任选一条）：

```bash
wget -O sing-box-plus.sh https://raw.githubusercontent.com/Alvin9999-newpac/Sing-Box-Plus/main/sing-box-plus.sh && chmod +x sing-box-plus.sh && bash sing-box-plus.sh
```

```bash
curl -fsSL -o sing-box-plus.sh https://raw.githubusercontent.com/Alvin9999-newpac/Sing-Box-Plus/main/sing-box-plus.sh && chmod +x sing-box-plus.sh && bash sing-box-plus.sh
```

> 💡 **复制命令的方法**：用鼠标右键复制整个命令，然后在 Xshell 窗口里点鼠标右键粘贴进去（Ctrl+C 和 Ctrl+V 无效），接着按回车键。

> ⚠️ 如果输入安装命令后提示 `wget: command not found`，说明服务器系统没有自带 wget，可以改用上面第二条 curl 命令，或者先安装 wget：
>
> - Debian / Ubuntu：`apt-get install -y wget`
> - CentOS / Rocky / AlmaLinux：`yum install -y wget`

> ⚠️ 如果服务器上安装过其他 sing-box 脚本，请先卸载。

**脚本演示**（截图为旧版本，菜单和节点数以实际为准）：

**第 1 步**：把安装命令粘贴到 VPS 服务器里：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/2025-sing-box-1.png)

**第 2 步**：按回车键，脚本下载完成后会出现管理界面：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/2025-sing-box-2.png)

**第 3 步**：输入数字 1 并按回车，脚本全自动安装，完成后会直接显示全部节点的分享链接：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/2025-sing-box-3.png)

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/2025-sing-box-4.png)

**第 4 步**：用鼠标复制所有节点链接，一键导入到客户端中（导入方法见[客户端使用](#-客户端下载及使用)）。以 v2rayN 为例，导入后的界面如下：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/2025-sing-box-5.png)

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/2025-sing-box-6.png)

**脚本的其他功能**（输入 `bash sing-box-plus.sh` 进入管理菜单）：

| 选项 | 功能 |
| --- | --- |
| 1 | 安装 / 部署（已安装时重新生成配置，端口和密码不变） |
| 2 | 查看分享链接（IPv4） |
| 3 | 重启服务 |
| 4 | 一键更换所有端口 |
| 5 | 一键开启 BBR 加速（推荐开启） |
| 6 | 查看分享链接（IPv6） |
| 7 | 订阅链接（开启 / 查看 / 关闭） |
| 8 | 卸载 |

> 📌 **老用户请更新**：v4.8.1 已发布，之前装过的请重新运行上面的安装命令下载新脚本，再执行一次「1) 安装/部署」。端口和密码不变，只有原来使用微软域名的 Reality 节点需要重新导入。

#### 2.4 默认部署的节点

| # | 直连节点 | 说明 |
| --- | --- | --- |
| 1 | VLESS Reality（Vision 流） | |
| 2 | VLESS gRPC Reality | |
| 3 | Trojan Reality | |
| 4 | VMess WS | |
| 5 | Hysteria2 | 自签证书 |
| 6 | Hysteria2 + 混淆（salamander） | 自签证书 |
| 7 | Shadowsocks 2022（2022-blake3-aes-256-gcm） | 容易被封，不推荐 |
| 8 | Shadowsocks（aes-256-gcm） | 容易被封，不推荐 |
| 9 | TUIC v5 | 自签证书 |
| 10 | AnyTLS | 需要较新版本的客户端 |

**WARP 节点（10 个）**：和上面 10 种一样，节点名带 `-warp`，出站经过 Cloudflare WARP，出口 IP 变成 Cloudflare 的，**解锁 Gemini、ChatGPT、Netflix、YouTube 等网站就用这 10 个节点**。

***

### 💻 客户端下载及使用

**各平台详细教程**：[v2ray 各平台图文使用教程](https://github.com/Alvin9999-newpac/fanqiang/wiki/v2ray%E5%90%84%E5%B9%B3%E5%8F%B0%E5%9B%BE%E6%96%87%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B)

| 平台 | 客户端 | 下载 |
| --- | --- | --- |
| Windows / Mac / Linux | v2rayN | [GitHub 最新版下载](https://github.com/2dust/v2rayN/releases/latest) |

> 💡 v2rayN 的安装包都已自带内核，按自己的系统下载对应的压缩包即可。AnyTLS 节点需要较新版本的客户端，建议使用最新版。

> ⚠️ **v2rayN 用户注意**：新版 v2rayN 的内核已不支持 `allowInsecure`，Hysteria2 节点请导入「查看分享链接」里单独列出的 4 条带 `pcs=` 的链接，否则会连不上。

以 Windows 版 v2rayN 为例：

**第 1 步**：下载 v2rayN 客户端，解压缩后打开 v2rayN.exe：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/v2rayn202500.png)

**第 2 步**：在任务栏中找到蓝色 V 图标，单击打开客户端界面。复制节点链接后，点击「配置项」→「从剪贴板导入分享链接」，即可把节点导入到软件中，可以批量导入。也可以扫描二维码或者手动填写节点信息：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/v2rayn202501.png)

**第 3 步**：鼠标选中想用的节点，右键选择「设为活动配置文件」或者按回车，启用该节点。软件每次只能启用 1 个节点：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/v2rayn202504.png)

**第 4 步**：在任务栏中右键 v2rayN 图标，选择「自动配置系统代理」，之后就可以通过浏览器翻墙了：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/v2rayn202502.png)

**路由说明**：路由选择「绕过大陆」（上图），国内没有被封的网址不走代理；路由选择「全局」（下图），所有网址都走代理：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/v2rayn202503.png)

**快速检测节点是否有效**：选中所有节点，右键选择「测试配置文件真连接延迟」，如果延迟结果是「-1」，说明该节点不可用，反之节点可用：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/v2rayn202505.png)

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/v2rayn202506.png)

***

📮 有问题可以发邮件至海外邮箱 rebeccalane27@gmail.com