## IPv6 开启与配置教程

> **更新时间**：2025年10月26日

适用于 **Windows 7/8/10/11、macOS、Linux、路由器（以 TP-LINK 为例）和手机**。

> ⚠️ **为什么要提前开启 IPv6**：2025年8月20日凌晨 00:34–01:48（UTC+8），大陆网络发生突发性大规模异常，境外 IPv4 443 端口（HTTPS 加密访问）流量在此期间一度被全面屏蔽。虽然只持续了一小时左右，但不少人推测这可能是长城防火墙（GFW）升级后的深夜测试演练。根据网络社区反馈，当时 IPv6 网络翻墙并未受阻。考虑到未来类似的大规模封锁可能成为常态，建议提前学会开启并使用 IPv6 网络。

**快速跳转**：[地址判断](#-先判断你的-ipv6-地址是否有效) · [路由器](#-一路由器开启-ipv6tp-link-示例) · [Windows](#-二windows-781011) · [macOS](#-三macos) · [Linux](#-四linux) · [手机](#-五手机) · [检测](#-六检测-ipv6-是否可用)

***

### 🔍 先判断：你的 IPv6 地址是否有效

开启后查看本机 IPv6 地址（查看方法见[第六部分](#-六检测-ipv6-是否可用)），对照下表判断：

| 地址开头 | 归属 | 是否可用 |
| --- | --- | --- |
| `240e:` | 中国电信 | ✅ 公网 IPv6 |
| `2408:` | 中国联通 | ✅ 公网 IPv6 |
| `2409:` | 中国移动 | ✅ 公网 IPv6 |
| `2001:da8:`、`2001:250:`、`240c:` | 教育网 CERNET（高校/科研网络） | ✅ 公网 IPv6 |
| 其他以 `2` 或 `3` 开头（如 `2402:`） | 其他运营商、企业或机房网络 | ✅ 一般也是公网 IPv6 |
| `2001:0:` | Windows 自带的 Teredo 隧道 | ❌ 不是真正的 IPv6 |
| `fe80:` | 链路本地地址（只在局域网内有效） | ❌ 不是公网 IPv6 |
| `fd` 或 `fc` 开头 | 路由器分配的内网地址 | ❌ 不是公网 IPv6 |

> 📌 **说明**：如果只有 `fe80:` 开头的地址，说明系统虽然开了 IPv6，但还没从运营商拿到公网 IPv6 地址，需要先在路由器上开启。

***

### 📡 一、路由器开启 IPv6（TP-LINK 示例）

> 💡 **提示**：路由器底部一般印有登录网址、用户名和密码。先确认路由器当前的 **IPv4 上网方式**，再按对应情况设置。

#### 情况 1：IPv4 为「宽带拨号上网」→ IPv6 选「宽带拨号上网」

**第 1 步**：确认路由器上网方式为宽带拨号，且拨号成功后能正常上网，上网设置界面如下图：

![tplink图1](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/tplink-1.png)

**第 2 步**：进入「路由器管理界面 → 路由设置 → IPv6 设置」，开启 IPv6 功能，WAN 口连接类型选择 **宽带拨号上网**，勾选 **复用 IPv4 拨号链路**，点击「连接」：

![tplink图2](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/tplink-2.png)

#### 情况 2：IPv4 为「自动获得 IP 地址」→ IPv6 选「桥模式」

**第 1 步**：确认路由器上网方式为自动获得 IP 地址，且获取地址后能正常上网，上网设置界面如下图：

![tplink图3](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/tplink-3.png)

**第 2 步**：进入「路由器管理界面 → 路由设置 → IPv6 设置」，开启 IPv6 功能，WAN 口连接类型选择 **桥模式**，点击「保存」：

![tplink图4](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/tplink-4.png)

资料来源：[TP-LINK 官方说明](https://smb.tp-link.com.cn/service/detail_article_4739.html)

> ⚠️ **注意**：不同品牌路由器开启 IPv6 的方法有差异。如果设置不成功，建议联系路由器官方客服，或在网上搜索「自己的路由器型号 + IPv6 开启方法」。

***

### 🪟 二、Windows 7/8/10/11

1. 打开 **控制面板 → 网络和共享中心 → 更改适配器设置**（也可以按 `Win + R`，输入 `ncpa.cpl` 回车直接打开）
2. 右键当前使用的网络连接 → **属性**
3. 勾选 **Internet 协议版本 6 (TCP/IPv6)** → **确定**
4. 双击 **Internet 协议版本 6 (TCP/IPv6)**，IPv6 地址和 DNS 服务器建议都选 **自动获得**

![Windows开启ipv6图1](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/2025-ipv6-1.png)

![Windows开启ipv6图2](https://cdn.jsdelivr.net/gh/Alvin9999-newpac/pac2/softimag/2025-ipv6-2.png)

***

### 🍎 三、macOS

| 系统版本 | 设置路径 |
| --- | --- |
| macOS 13 及以上 | **系统设置 → 网络** → 选择 Wi-Fi 或以太网 → **详细信息 → TCP/IP** |
| macOS 12 及以下 | **系统偏好设置 → 网络** → 选择当前网络 → **高级 → TCP/IP** |

在「配置 IPv6」中选择：

- **自动**（推荐，默认选项，从路由器自动获取）
- **手动**（仅在运营商分配了固定 IPv6 时使用，需填写 IPv6 地址、前缀长度和路由器地址）

***

### 🐧 四、Linux

> 💡 **提示**：大多数情况下，路由器开启 IPv6 后 Linux 会自动获取地址，**不需要手动配置**。只有自动获取失败，或运营商分配了固定 IPv6 时，才需要下面的设置。命令中的 `eth0` 要换成你自己的网卡名（如 `ens33`、`enp0s3`），`2001:db8::` 开头的地址是示例地址，要换成实际分配给你的地址。

#### 1. 查看 IPv6 状态

```bash
ip -6 addr show
```

看到 `scope global` 且以 `240e:`、`2408:`、`2409:` 等开头的地址，说明已经获取到公网 IPv6。

#### 2. 临时配置（重启后失效）

```bash
sudo ip -6 addr add 2001:db8::1234/64 dev eth0
sudo ip -6 route add default via 2001:db8::1 dev eth0
```

#### 3. 永久配置

**Ubuntu（Netplan）**

编辑 `/etc/netplan/` 目录下的 `.yaml` 文件（文件名因系统而异，如 `01-netcfg.yaml`、`50-cloud-init.yaml`）：

```yaml
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: true          # 保留 IPv4，改成 no 会断网
      dhcp6: true          # 自动获取 IPv6
      # 运营商分配了固定 IPv6 时，去掉下面几行开头的 # 并改成自己的地址：
      # addresses:
      #   - 2001:db8::1234/64
      # routes:
      #   - to: default
      #     via: 2001:db8::1
      nameservers:
        addresses: [2001:4860:4860::8888, 2606:4700:4700::1111]
```

应用配置：

```bash
sudo netplan apply
```

> ⚠️ **注意**：YAML 文件对缩进要求严格，只能用空格，不能用 Tab。远程服务器建议先用 `sudo netplan try` 测试，配置有误会在 120 秒后自动回滚，避免失联。Ubuntu 桌面版也可以直接在「设置 → 网络 → IPv6」里选择「自动」。

**CentOS 7**

编辑 `/etc/sysconfig/network-scripts/ifcfg-eth0`，加入：

```ini
IPV6INIT=yes
IPV6_AUTOCONF=yes
# 运营商分配了固定 IPv6 时，改用下面几行（地址换成自己的）：
# IPV6_AUTOCONF=no
# IPV6ADDR=2001:db8::1234/64
# IPV6_DEFAULTGW=2001:db8::1
DNS1=2001:4860:4860::8888
DNS2=2606:4700:4700::1111
```

重启网络：

```bash
sudo systemctl restart network
```

**RHEL / Rocky / AlmaLinux 8 及以上、CentOS Stream**

这些系统默认使用 NetworkManager，没有 `network` 服务，用 `nmcli` 配置：

```bash
nmcli connection show                                   # 查看连接名
sudo nmcli connection modify "连接名" ipv6.method auto   # 自动获取 IPv6
sudo nmcli connection up "连接名"                        # 重新连接，使配置生效
```

***

### 📱 五、手机

- 手机流量（电话卡）一般由运营商自动分配 IPv6 地址，无需设置。
- 安卓手机如果没有 IPv6：进入 **设置 → 移动网络 → 接入点名称（APN）**，编辑当前 APN，把「APN 协议」和「APN 漫游协议」改为 **IPv4/IPv6**（不同品牌路径略有差异）。
- 开启手机热点后，连接热点的电脑一般也能获取到 IPv6 网络。

***

### ✅ 六、检测 IPv6 是否可用

#### 1. 浏览器检测

打开 [https://testipv6.cn](https://testipv6.cn)，若能显示 IPv6 地址并通过测试，说明 IPv6 已启用。

#### 2. 命令行查看 IPv6 地址

**Windows**：打开命令提示符（CMD），输入：

```
ipconfig
```

在当前网络适配器下查看「IPv6 地址」一项（「临时 IPv6 地址」也属正常）。

**macOS**：打开终端，输入：

```bash
ifconfig | grep inet6
```

**Linux**：打开终端，输入：

```bash
ip -6 addr show
```

看到以 `240e:`、`2408:`、`2409:` 等开头的地址即为启用成功，具体对照[地址判断表](#-先判断你的-ipv6-地址是否有效)。

#### 3. Ping 测试

```bash
ping -6 www.baidu.com    # Windows / Linux
ping6 www.baidu.com      # macOS
```

若能正常返回数据包，说明 IPv6 网络可用。

***

📮 教程如有需要完善的地方，可以发邮件至海外邮箱 rebeccalane27@gmail.com