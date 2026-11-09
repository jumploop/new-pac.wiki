## Linux 翻墙软件

> **更新时间**：2026年3月27日

**快速跳转**：[v2rayN](#一linux-v2rayn-免费翻墙软件) · [Hiddify](#二linux-hiddify-免费翻墙软件) · [高速机场](#三高速机场付费)

**免费账号**：[免费SS/SSR账号获取地址](https://github.com/Alvin9999-newpac/fanqiang/wiki/ss%E5%85%8D%E8%B4%B9%E8%B4%A6%E5%8F%B7) · [免费v2ray账号获取地址](https://github.com/Alvin9999-newpac/fanqiang/wiki/v2ray%E5%85%8D%E8%B4%B9%E8%B4%A6%E5%8F%B7)

***

### 一、Linux v2rayN 免费翻墙软件

版本：[v2rayN 7.15.7](https://github.com/2dust/v2rayN/releases/tag/7.15.7)

DEB 包用于 Debian / Ubuntu 系，RPM 包用于 Red Hat 系：

| 类型 | 文件 | 下载 |
| --- | --- | --- |
| DEB · 64 位 | v2rayN-linux-64.deb | [国外云盘](https://download.840899.xyz/v2rayN-linux-64.deb) · [GitHub](https://github.com/2dust/v2rayN/releases/download/7.15.7/v2rayN-linux-64.deb) |
| DEB · ARM64 | v2rayN-linux-arm64.deb | [国外云盘](https://download.840899.xyz/v2rayN-linux-arm64.deb) · [GitHub](https://github.com/2dust/v2rayN/releases/download/7.15.7/v2rayN-linux-arm64.deb) |
| RPM · ARM64 | v2rayN-linux-rhel-arm64.rpm | [国外云盘](https://download.840899.xyz/v2rayN-linux-rhel-arm64.rpm) · [GitHub](https://github.com/2dust/v2rayN/releases/download/7.15.7/v2rayN-linux-rhel-arm64.rpm) |

**安装**：在下载目录打开终端，按安装包类型执行（文件名换成你下载的那个）：

```bash
# DEB 包（Debian / Ubuntu 等），用 apt 安装
sudo apt install ./v2rayN-linux-64.deb

# RPM 包（Red Hat / Fedora / Rocky 等），用 dnf 安装
sudo dnf install ./v2rayN-linux-rhel-arm64.rpm
```

👉 [免费SS/SSR账号获取地址](https://github.com/Alvin9999-newpac/fanqiang/wiki/ss%E5%85%8D%E8%B4%B9%E8%B4%A6%E5%8F%B7) · [免费v2ray账号获取地址](https://github.com/Alvin9999-newpac/fanqiang/wiki/v2ray%E5%85%8D%E8%B4%B9%E8%B4%A6%E5%8F%B7)

***

### 二、Linux Hiddify 免费翻墙软件

| 文件 | 版本 | 下载 |
| --- | --- | --- |
| Hiddify-Linux-x64.AppImage | v2.05 | [国外云盘](https://download.840899.xyz/Hiddify-Linux-x64.AppImage) · [GitHub](https://github.com/hiddify/hiddify-next/releases) |

#### 使用教程

**第 1 步**：下载 Hiddify-Linux-x64.AppImage。如果下载的是压缩包，先把文件解压出来。

**第 2 步**：检查文件有没有执行权限。假设文件在主目录的"下载"（Downloads）文件夹里，运行：

```bash
ls -la ~/Downloads/Hiddify-Linux-x64.AppImage
```

如果输出类似下面这样，开头带 `x`，说明已经有执行权限：

```text
-rwxr-xr-x 1 user user 26272960 Sep 30 07:55 /home/user/Downloads/Hiddify-Linux-x64.AppImage
```

如果没有 `x`，先加上执行权限：

```bash
chmod +x ~/Downloads/Hiddify-Linux-x64.AppImage
```

**第 3 步**：双击文件运行，或者在终端里运行：

```bash
~/Downloads/Hiddify-Linux-x64.AppImage
```

> 💡 **运行没反应、提示缺少 FUSE**：AppImage 需要 FUSE 2。Ubuntu 22.04 先运行 `sudo apt install libfuse2`，Ubuntu 24.04 先运行 `sudo apt install libfuse2t64`，然后再打开。

**第 4 步**：第一次运行时，可以点击 Language 把语言改成中文，点击"开始"进入配置界面。

**第 5 步**：点击"+ 新的配置文件"，打开下面的免费账号网址，找到 ss 或者 v2ray 节点的一键导入链接，复制链接，点击"剪贴板添加"。

👉 [免费SS/SSR账号获取地址](https://github.com/Alvin9999-newpac/fanqiang/wiki/ss%E5%85%8D%E8%B4%B9%E8%B4%A6%E5%8F%B7) · [免费v2ray账号获取地址](https://github.com/Alvin9999-newpac/fanqiang/wiki/v2ray%E5%85%8D%E8%B4%B9%E8%B4%A6%E5%8F%B7)

***

### 三、高速机场（付费）

[w1.v2free.cyou](https://w1.v2free.cyou/auth/register?code=UsUP) 是海外人士运营的高速翻墙服务，2020年开始已稳定运行6年。支持 Windows / MAC / iOS / 安卓 / Linux / 路由器等各平台高速翻墙：解锁大多数流媒体（Netflix、TVB、HKTV、ViuTV 等），1080P 高清视频、4K 高清视频秒开，超低延迟。任意套餐的高速节点都支持访问 openAI ChatGPT。

- **节点**：台湾、香港、韩国、日本、美国、新加坡等，付费套餐节点包括 v2ray 节点和 SS 节点。截至2023年9月14日，节点共100个左右。
- **套餐**：试用套餐5元（5天）、月付套餐A 20元、月付套餐B 39元、月付套餐C 58元、年付套餐A 168元、年付套餐A2 218元等，[套餐购买](https://w1.v2free.cyou/auth/register?code=UsUP)。
- **详细介绍及购买方法**：[V2free机场](https://github.com/Alvin9999-newpac/fanqiang/wiki/V2free%E6%9C%BA%E5%9C%BA)
- 有问题也可以问在线客服。

***

📮 有问题可以发邮件至海外邮箱 rebeccalane27@gmail.com