## 一键搭建科学上网工具 ProxySU

> **更新时间**：2026年4月16日

ProxySU 是一款 Windows 科学上网搭建软件，**不用输入代码、不用脚本**，支持一键搭建 V2Ray、Xray、Trojan、NaiveProxy、Trojan-Go、Hysteria、Brook、MTProto Go、ShadowsocksR（SSR）、Shadowsocks-libev 及相关插件。

> 📌 **使用提醒**：ProxySU 的安装流程是假设在全新系统下、没有装过以上代理软件。如果已经安装过，最好将系统重装一下，会减少很多麻烦。ProxySU 在开发过程中一般在 [Vultr](https://www.vultr.com/?ref=7048874) 的 VPS 中测试，测试系统版本为：CentOS 7/8、Debian 9/10、Ubuntu 18.04/20.04（推荐 Debian 10）。[ProxySU 官网](https://github.com/proxysu/ProxySU)

ProxySU-v2.2.2 示意图：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/ps1.jpg)

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/ps11.jpg)

| 步骤 | 内容 |
| --- | --- |
| 第一步 | [购买服务器，获得 IP 和密码](#-第一步购买服务器获得-ip-和密码) |
| 第二步 | [ProxySU 下载及搭建](#-第二步proxysu-下载及搭建) |

**快速跳转**：[购买服务器](#-第一步购买服务器获得-ip-和密码) · [下载 ProxySU](#1-下载-proxysu) · [演示 1：SSR](#3-演示-1搭建-ssr) · [演示 2：v2ray](#4-演示-2搭建-v2ray) · [演示 3：trojan](#5-演示-3搭建-trojan) · [其他搭建方法](#-其他搭建方法)

***

### 🛒 第一步：购买服务器，获得 IP 和密码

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

**第 6 步**：点击系统名字会弹出具体版本，推荐 **Debian 11**（ProxySU 是较老的工具，搭建 SSR 等协议不支持版本较高的系统。Debian 11 已于 2026年8月31日停止安全更新，如果想用新系统，建议改用下面[其他搭建方法](#-其他搭建方法)里的一键脚本）：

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

### 🧰 第二步：ProxySU 下载及搭建

#### 1. 下载 ProxySU

| 版本 | 下载 | 说明 |
| --- | --- | --- |
| ProxySU-v2.5.7 | [国外云盘下载1](https://download.574981.xyz/ProxySU-v2.5.7.zip) · [国外云盘下载2](https://d.dtku35.xyz/ProxySU-v2.5.7.zip) | 比较老的版本，文件很小（798KB），保留了 SSR 和 SS 搭建 |
| 最新版 | [GitHub 下载](https://github.com/proxysu/ProxySU/releases) | 不支持 SSR 和 SS |

除了 SSR、SS，还可以搭建 v2ray、trojan 等。**如果搭建的协议有 TLS 字样就需要域名，如果没有 TLS 就不用域名。**

> ⚠️ **注意**：Windows 系统需要安装 [Microsoft .NET Framework 4.0](https://dotnet.microsoft.com/download/dotnet-framework/thank-you/net40-offline-installer) 及以上版本。

#### 2. 填写服务器信息

**第 1 步**：解压后打开 ProxySU：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/ps1.jpg)

**第 2 步**：填上第一步购买的 VPS 服务器 IP 和密码，端口 22 和用户 root 保持默认，然后选择想搭建的科学上网工具。

> ⚠️ **注意**：ProxySU-v2.5.7 版本就算没有域名，也需要在界面上填写 1 个邮箱，可以是真实的，也可以随便填写 1 个，比如 [123456@gmail.com](mailto:123456@gmail.com)，不然软件无法正常运行。

#### 3. 演示 1：搭建 SSR

> ⚠️ **注意**：服务器系统推荐 Debian 11 或者 Ubuntu 20.04。SSR 脚本不支持版本较高的系统，会导致 SSR 无法启动成功。

**第 1 步**：选中 SSR 模板库：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/ssr0908-1.png)

**第 2 步**：SSR 模板库只有 SSR+TLS+Caddy，需要域名，第一次购买域名可以参考[域名购买教程](https://github.com/Alvin9999-newpac/fanqiang/wiki/%E5%9F%9F%E5%90%8D%E8%B4%AD%E4%B9%B0%E6%95%99%E7%A8%8B)。证书申请需要填写一个邮箱，可以填写真实的，也可以随便填写一个，比如 123455@gmail.com。伪装域名可以不填；如果填写，可以填一个在大陆可以访问的域名，比如 bing.com、www.microsoft.com 等，伪装域名前面不要加 `https://`。

**第 3 步**：出现下图的信息就是搭建成功了。Debian 系统搭建过程中会开启 BBR 加速：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/ssr0908-3.png)

**第 4 步**：搭建完成后会弹出账号信息，可以手动填写到 SSR 客户端，也可以复制一键导入链接：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/ssr0908-6.png)

#### 4. 演示 2：搭建 v2ray

**第 1 步**：选中 v2ray 模板库：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/ssr0908-4-1.png)

同样需要在界面上填写 1 个邮箱（真实的或随便填写 1 个，比如 123456@gmail.com），不然软件无法正常运行：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/v2ray0910-1.png)

**第 2 步**：在 v2ray 模板库中选中想要搭建的协议。有的协议不需要域名，可以直接搭建；有的需要域名，要提前购买域名并绑定服务器 IP。**如果搭建的协议有 TLS 字样就需要域名，如果没有 TLS 就不用域名。** 第一次购买域名可以参考[域名购买教程](https://github.com/Alvin9999-newpac/fanqiang/wiki/%E5%9F%9F%E5%90%8D%E8%B4%AD%E4%B9%B0%E6%95%99%E7%A8%8B)。选好后点击「确定」。

WebSocket+TLS+Web 协议（需要域名）：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/v2ray0910-2.png)

WebSocket 协议（不需要域名）：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/v2ray0910-3.png)

**第 3 步**：点击「V2ray一键安装」，软件会自动搭建：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/v2ray0910-4.png)

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/v2ray0910-5.png)

如果服务器是 Debian 或 Ubuntu 系统，软件会自动开启 BBR 加速。

**第 4 步**：部署完后会自动弹出账号配置信息，并且在文件夹中也会自动生成相关配置文件及客户端下载地址：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/ps7.jpg)

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/ps8.jpg)

**第 5 步**：把账号信息里的 vmess 地址复制下来，然后右键 v2rayN 图标，选择「从剪贴板导入批量URL」（新版 v2rayN 为「配置项 → 从剪贴板导入分享链接」）：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/111.jpg)

> 💡 如果忘记了 vmess 地址，文件夹中的 url.txt 文档里有。

#### 5. 演示 3：搭建 trojan

**第 1 步**：选中 trojan 模板库，填写服务器 IP、服务器密码、端口 22、用户 root、Email，以及绑定服务器 IP 的域名、伪装网站（选填），最后点击「Trojan一键安装」：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/trojan0908-1.png)

**第 2 步**：出现下图的信息就是搭建成功了。Debian 系统搭建过程中会开启 BBR 加速：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/trojan0908-2.png)

**第 3 步**：最后会弹出账号信息：

![](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/trojan0908-3.png)

***

### 🔗 其他搭建方法

除了 ProxySU，还可以用 SSH 工具连接 VPS 后使用一键脚本来搭建，参考以下教程：

| 教程 | 说明 |
| --- | --- |
| [自建 Shadowsocks/SSR 服务器教程](https://github.com/Alvin9999-newpac/fanqiang/wiki/%E8%87%AA%E5%BB%BAss%E6%9C%8D%E5%8A%A1%E5%99%A8%E6%95%99%E7%A8%8B) | SS / SSR 一键脚本 |
| [自建 V2Ray 服务器教程](https://github.com/Alvin9999-newpac/fanqiang/wiki/%E8%87%AA%E5%BB%BAv2ray%E6%9C%8D%E5%8A%A1%E5%99%A8%E6%95%99%E7%A8%8B) | sing-box / Xray 一键脚本 |
| [自建 Trojan 服务器教程](https://github.com/Alvin9999-newpac/fanqiang/wiki/%E8%87%AA%E5%BB%BAtrojan%E6%9C%8D%E5%8A%A1%E5%99%A8%E6%95%99%E7%A8%8B) | Trojan Reality，无需域名 |
| [自建 Hysteria 服务器教程](https://github.com/Alvin9999-newpac/fanqiang/wiki/%E8%87%AA%E5%BB%BAhysteria%E6%9C%8D%E5%8A%A1%E5%99%A8%E6%95%99%E7%A8%8B) | Hysteria2，适合线路差、高峰期慢 |
| [一键搭建多个协议节点教程](https://github.com/Alvin9999-newpac/fanqiang/wiki/%E4%B8%80%E9%94%AE%E6%90%AD%E5%BB%BA%E5%A4%9A%E4%B8%AA%E5%8D%8F%E8%AE%AE%E8%8A%82%E7%82%B9%E6%95%99%E7%A8%8B) | 一次安装 20 个节点 |
| [VPS 解锁 Gemini、ChatGPT、Netflix 等网站教程](https://github.com/Alvin9999-newpac/fanqiang/wiki/vps%E8%A7%A3%E9%94%81Gemini%E3%80%81ChatGPT%E3%80%81Netflix%E7%AD%89%E7%BD%91%E7%AB%99%E6%95%99%E7%A8%8B) | 用 WARP 节点解锁 |

***

📮 有问题可以发邮件至海外邮箱 rebeccalane27@gmail.com