## Mac 翻墙软件

> **更新时间**：2025年11月26日

**快速跳转**：[准备工作](#-准备工作允许打开第三方-app) · [v2rayN](#一mac-v2rayn-免费翻墙软件) · [Hiddify](#二mac-hiddify-免费翻墙软件) · [SSR](#三mac-ssr-免费翻墙软件) · [高速机场](#四高速机场付费) · [神盾VPN](#五mac-神盾vpn付费)

***

### 🔓 准备工作：允许打开第三方 App

Mac 默认会阻止第三方应用运行，可以用下面两种方法开启权限。

#### 方法一：通过系统设置开启（已显示"任何来源"时）

1. 打开 **系统偏好设置 → 安全性与隐私 → 通用**。
2. 点击左下角的 **🔒 锁图标**，输入密码解锁。
3. 将 **"允许从以下位置下载的应用"** 设置为 **"任何来源"**。

#### 方法二：用终端启用"任何来源"（最通用，适用于多数情况）

1. 打开 **终端（Terminal）**。
2. 输入以下命令并回车：
   ```bash
   sudo spctl --master-disable
   ```
3. 输入电脑密码（输入时不会显示字符）。
4. 回到 **系统偏好设置 → 安全性与隐私 → 通用**。
5. 选择新出现的 **"任何来源"** 选项。

#### 解决"软件已损坏，无法打开"（强制运行）

打开某些未签名的软件时，如果提示：

- "xxx 已损坏，无法打开"
- "无法验证开发者"
- "已被隔离"

这是 macOS 自动给软件加上了隔离标记（Quarantine），可以用下面的命令强制运行：

```bash
xattr -cr /Applications/你的App.app
```

例如 v2rayN：

```bash
xattr -cr /Applications/v2rayN.app
```

***

### 一、Mac v2rayN 免费翻墙软件

Mac 客户端 v2rayN 7.15.7，按自己 Mac 的芯片类型下载：

| 芯片 | 文件 | 下载 |
| --- | --- | --- |
| Apple M 芯片 | v2rayN-macos-arm64.dmg | [国外云盘](https://download.840899.xyz/v2rayN-macos-arm64.dmg) · [GitHub](https://github.com/2dust/v2rayN/releases/download/7.15.7/v2rayN-macos-arm64.dmg) |
| Intel 芯片 | v2rayN-macos-64.dmg | [国外云盘](https://download.840899.xyz/v2rayN-macos-64.dmg) · [GitHub](https://github.com/2dust/v2rayN/releases/download/7.15.7/v2rayN-macos-64.dmg) |

> ⚠️ **注意**：安装包没有签名，打开时会提示应用已损坏，安装后需要在终端运行：
> ```bash
> xattr -cr /Applications/v2rayN.app
> ```

![](https://github.com/Alvin9999-newpac/pac2/raw/main/softimag/v2rayn202508.png)

#### 安装教程

**第 1 步**：根据 Mac 的芯片类型，下载 v2rayN-macos-arm64.dmg 或 v2rayN-macos-64.dmg。

**第 2 步**：双击打开下载的文件，弹出 v2rayN Installer 窗口，把 v2rayN 图标拖到 Applications 图标上。

![](https://github.com/Alvin9999-newpac/pac2/raw/main/softimag/macv2rayn202501.jpg)

**第 3 步**：如果屏幕弹出下面的窗口，继续往下操作。

![](https://github.com/Alvin9999-newpac/pac2/raw/main/softimag/macv2rayn202502.jpg)

![](https://github.com/Alvin9999-newpac/pac2/raw/main/softimag/macv2rayn202503.jpg)

**第 4 步**：在设置中找到 v2rayN 的路径：设置 Settings → General → About → System Report，点开 System Report。

![](https://github.com/Alvin9999-newpac/pac2/raw/main/softimag/macv2rayn202512.jpg)

**第 5 步**：在 System Report 左边找到 Software，点开其中的 Applications，右边往下滑找到 v2rayN，点开后复制它的位置 Location：`/Applications/v2rayN.app`。

![](https://github.com/Alvin9999-newpac/pac2/raw/main/softimag/macv2rayn202505.jpg)

**第 6 步**：在应用程序 Applications 里搜索 Terminal（终端）并打开，输入强制启动命令后回车，再输入本机密码（输入时屏幕不显示任何东西），回车：

```bash
xattr -cr /Applications/v2rayN.app
```

![](https://github.com/Alvin9999-newpac/pac2/raw/main/softimag/macv2rayn202506.jpg)

**第 7 步**：在应用程序 Applications 里找到 v2rayN 图标，双击打开。参考上面的[允许打开第三方 App](#-准备工作允许打开第三方-app)，在"设置"→"隐私与安全性"→"安全性"中选择"仍要打开"，然后打开 v2rayN 客户端。

**第 8 步**：从节点网站一键复制节点链接，在 v2rayN 左上角"配置"Configurations 中选择 Import Share Links from clipboard（Ctrl+V）粘贴导入，可以一次导入多个节点。

![](https://github.com/Alvin9999-newpac/pac2/raw/main/softimag/macv2rayn202507.jpg)

**第 9 步**：在 v2rayN 屏幕下方的代理 Proxy 选项中选 "Set system proxy"，在它右边的 V3 选项中选 "V3-全局 (Global)"。

![](https://github.com/Alvin9999-newpac/pac2/raw/main/softimag/macv2rayn202508.jpg)

**第 10 步**：右击已导入的节点，选择 "Set as active Configuration (Enter)"（或直接回车）。选中的节点会显示红色的 "Active" 标记，屏幕右上角的 v2rayN 图标变红，这时就已经连上了。

![](https://github.com/Alvin9999-newpac/pac2/raw/main/softimag/macv2rayn202509.jpg)

![](https://github.com/Alvin9999-newpac/pac2/raw/main/softimag/macv2rayn202510.jpg)

此时外网应该已经连接上。

👉 [点我获取免费v2ray账号](https://github.com/Alvin9999-newpac/fanqiang/wiki/v2ray%E5%85%8D%E8%B4%B9%E8%B4%A6%E5%8F%B7)

***

### 二、Mac Hiddify 免费翻墙软件

Mac 客户端 Hiddify 2.5.7，文件名称：Hiddify-MacOS.dmg

| 文件 | 下载 |
| --- | --- |
| Hiddify-MacOS.dmg | [国外云盘](https://download.840899.xyz/Hiddify-MacOS.dmg) · [GitHub](https://github.com/hiddify/hiddify-app/releases) |

**安装**：

![](https://github.com/Alvin9999-newpac/pac2/raw/main/softimag/mac-002.jpg)

**启动**：

> ⚠️ **【必读】** 如果提示无法打开"Hiddify"，看下图的解决方案，按图中 1、2、3、4 红字顺序操作。

![](https://github.com/Alvin9999-newpac/pac2/raw/main/softimag/mac-001.png)

![](https://github.com/Alvin9999-newpac/pac2/raw/main/softimag/mac-003.jpg)

**导入节点**：安装好后，点击"+ 新的配置文件"，找到 v2ray 节点的一键导入链接，复制链接，点击"剪贴板添加"。

![](https://github.com/Alvin9999-newpac/pac2/raw/main/softimag/mac-004.jpg)

![](https://github.com/Alvin9999-newpac/pac2/raw/main/softimag/mac-005.jpg)

👉 [点我获取免费v2ray账号](https://github.com/Alvin9999-newpac/fanqiang/wiki/v2ray%E5%85%8D%E8%B4%B9%E8%B4%A6%E5%8F%B7)

***

### 三、Mac SSR 免费翻墙软件

- [全平台SS/SSR客户端下载汇总](http://www.mediafire.com/folder/sfqz8bmodqdx5/shadowsocks相关客户端)
- 👉 [点我获取最新免费SSR账号](https://github.com/Alvin9999-newpac/fanqiang/wiki/ss%E5%85%8D%E8%B4%B9%E8%B4%A6%E5%8F%B7)

**SSR 客户端下载**：

| 文件 | 下载 |
| --- | --- |
| ShadowsocksX-NG-R8.dmg | [国外云盘](https://download.840899.xyz/ShadowsocksX-NG-R8.dmg) · [GitHub 最新版](https://github.com/shadowsocksr-backup/ShadowsocksX-NG/releases/download/1.4.2-R8-subscribe-alpha-3/ShadowsocksX-NG-R8.dmg) |

#### 使用教程（以 ShadowsocksX-NG-R8.dmg 为例）

**第 1 步**：打开下载的 DMG 文件，双击打开或者右键打开。

![](https://github.com/Alvin9999-newpac/pac2/raw/main/softimag/ssr202501.png)

**第 2 步**：屏幕右上方出现程序图标，点击图标 →"服务器"→"打开服务器设定"。

![](https://github.com/Alvin9999-newpac/pac2/raw/main/softimag/ssr202502.png)

![](https://github.com/Alvin9999-newpac/pac2/raw/main/softimag/ssr202503.png)

**第 3 步**：点击 + 进入服务器界面。

![](https://github.com/Alvin9999-newpac/pac2/raw/main/softimag/ssr202504.png)

**第 4 步**：手动填写服务器信息，包括服务器 IP、端口、加密方式、密码、协议和混淆。每一个参数都要填写正确，错一个都用不了。然后点击 OK。

![](https://github.com/Alvin9999-newpac/pac2/raw/main/softimag/ssr202505.png)

**第 5 步**：代理模式选择全局代理 Global Mode。

![](https://github.com/Alvin9999-newpac/pac2/raw/main/softimag/ssr202508.png)

**第 6 步**：最后选择启用软件。

![](https://github.com/Alvin9999-newpac/pac2/raw/main/softimag/ssr202509.png)

***

### 四、高速机场（付费）

[w1.v2free.cyou](https://w1.v2free.cyou/auth/register?code=UsUP) 是海外人士运营的高速翻墙服务，2020年开始已稳定运行6年。支持 Windows / MAC / iOS / 安卓 / Linux / 路由器等各平台高速翻墙：解锁大多数流媒体（Netflix、TVB、HKTV、ViuTV 等），1080P 高清视频、4K 高清视频秒开，超低延迟。任意套餐的高速节点都支持访问 openAI ChatGPT。

- **节点**：台湾、香港、韩国、日本、美国、新加坡等，付费套餐节点包括 v2ray 节点和 SS 节点。截至2024年10月22日，节点共100个左右。
- **套餐**：试用套餐5元（5天）、月付套餐A 20元、月付套餐B 39元、月付套餐C 58元、年付套餐A 168元、年付套餐A2 218元等，[套餐购买](https://w1.v2free.cyou/auth/register?code=UsUP)。
- **详细介绍及购买方法**：[V2free机场](https://github.com/Alvin9999-newpac/fanqiang/wiki/V2free%E6%9C%BA%E5%9C%BA)
- 有问题也可以问在线客服。

***

### 五、Mac 神盾VPN（付费）

免费试用，有限速。

| 项目 | 链接 |
| --- | --- |
| Mac 版下载 | [App Store](https://apps.apple.com/app/tipas-vpn/id6749783838) |
| 购买服务（官网） | [cn.tipas.net](https://cn.tipas.net) · 商店 [cn.tipas.net/shop2](https://cn.tipas.net/shop2/) |
| 购买服务（镜像） | [tipasvpn.com](https://tipasvpn.com) · 镜像站 [sd0501.com](https://sd0501.com) |
| 购买教程 | [tipasvpn.com/faq](https://tipasvpn.com/faq)（结账和常见问题里有说明和购买教程视频） |
| 官方客服邮箱 | support@tipas.net |

- **付款**：使用支付宝购买亚马逊礼品卡很方便。
- **8 折优惠码**：`TYZH`，两个网站都可以用，大小写没有关系。

#### 图文教程

**第 1 步**：如图点击"前往"，再点击"应用程序"。

![](https://github.com/Alvin9999-newpac/pac2/raw/main/softimag/mac1.png)

**第 2 步**：如图双击 dmg 文件打开，将 Tipas 拖拽到"应用程序"窗口里。

![](https://github.com/Alvin9999-newpac/pac2/raw/main/softimag/mac2.png)

**第 3 步**：右键单击"应用程序"中的 Tipas，选择"打开"，系统弹出"Tipas是从互联网下载的App。您確定要打开它吗？"，点击"打开"。

**第 4 步**：如图点击"打开安全性偏好设置"。

![](https://github.com/Alvin9999-newpac/pac2/raw/main/softimag/mac3.png)

**第 5 步**：如图点击。

![](https://github.com/Alvin9999-newpac/pac2/raw/main/softimag/mac4.png)

**第 6 步**：如图点击。

![](https://github.com/Alvin9999-newpac/pac2/raw/main/softimag/mac5.png)

**第 7 步**：如图点击。

![](https://github.com/Alvin9999-newpac/pac2/raw/main/softimag/mac6.png)

**第 8 步**：如图点击。

![](https://github.com/Alvin9999-newpac/pac2/raw/main/softimag/mac7.png)

**第 9 步**：如图。

![](https://github.com/Alvin9999-newpac/pac2/raw/main/softimag/mac8.png)

**第 10 步**：点击第 9 步图里右上角的圆形图标，设置账号密码并刷新中继器（需要购买服务后设置账号密码，然后刷新中继器）。

***

📮 有问题可以发邮件至海外邮箱 rebeccalane27@gmail.com