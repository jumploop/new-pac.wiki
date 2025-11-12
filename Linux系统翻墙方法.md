**2025年11月8日更新。**

***

**一：Linux hiddify免费翻墙软件**

Hiddify-Linux-x64.AppImage v2.05 [下载1](https://d2.freessr2.xyz/Hiddify-Linux-x64.AppImage)  [下载2](https://d.dtku35.xyz/Hiddify-Linux-x64.AppImage)

[github最新版下载](https://github.com/hiddify/hiddify-next/releases) [github镜像下载](https://dgithub.xyz/hiddify/hiddify-next/releases) 

首先，下载软件Hiddify-Linux-x64.AppImage。从压缩模式中提取下载的文件，然后使用以下命令检查它是否有权执行。

假设下载的文件位于主文件夹中的下载中，因此运行以下命令。

```bash
ls -la ~/Downloads/hiddify-linux-x64.AppImage
```
如果输出如下：

```bash
rwxr-xr-x 1 user user 26272960 Sep 30 07:55 ~/Downloads/hiddify-linux-x64.AppImage
```

这意味着它具有 x 或可执行权限，可以运行它。否则，需要在终端中运行命令来添加执行权限。

第一次运行它时可以单击Language更改语言为中文，点击开始会进入配置界面。

![](https://cdn.jsdelivr.net/gh/Alvin9999/pac2/softimag/hiddify-linux.png)

点击“+新的配置文件”，打开以下免费账号的网址，找到ss或者v2ray节点的一键导入链接，复制链接，点击“剪贴板添加”。

[免费SS/SSR账号获取地址](https://github.com/Alvin9999/new-pac/wiki/ss%E5%85%8D%E8%B4%B9%E8%B4%A6%E5%8F%B7)

[免费v2ray账号获取地址](https://github.com/Alvin9999/new-pac/wiki/v2ray%E5%85%8D%E8%B4%B9%E8%B4%A6%E5%8F%B7)

**二：Linux ss/ssr免费翻墙方法**

1、[Linux使用ss图形客户端Shadowosocks-QT5教程](https://shadowsockshelp.github.io/Shadowsocks/linux.html) (推荐)

2、[Linux客户端一键安装配置使用脚本(使用方法见注释)](https://github.com/the0demiurge/CharlesScripts/blob/master/charles/bin/ssr)

3、[Linux SSR 使用方法二](https://github.com/Turing2333/Detailed-tutorial-on-the-building-and-usage-of-SSR/blob/master/Instructions/Clients%20manual%20for%20each%20platform/Linux%20SSR%E7%9B%B8%E5%85%B3%E8%AF%B4%E6%98%8E.txt)

[全平台SS/SSR客户端下载汇总](http://www.mediafire.com/folder/sfqz8bmodqdx5/shadowsocks相关客户端)

[获取最新SS或SSR账号](https://github.com/Alvin9999/new-pac/wiki/ss%E5%85%8D%E8%B4%B9%E8%B4%A6%E5%8F%B7)
 
***

**三：Linux v2ray免费翻墙方法**

**安装 V2ray**

**注意：** 以下操作建议切换至 root 用户进行

**命令行安装**

如果你的网络可以直连 **Github** 那么可以直接执行命令进行安装：

- 安装和更新 V2ray

```bash
apt update && apt install -y curl
bash <(curl -L https://raw.githubusercontent.com/v2fly/fhs-install-v2ray/master/install-release.sh)
```

**手动安装**

若无法直连或者速度不理想，可以通过 [CloudFlare Workers](https://workers.cloudflare.com) 部署 Github 文件加速，参考项目：[gh-proxy](https://github.com/hunshcn/gh-proxy?tab=readme-ov-file)

部署流程：`Log in/Sign up` - `Create Worker` - 取名 - `Deploy` - `Edit Code` - 复制 [index.js](https://cdn.jsdelivr.net/gh/hunshcn/gh-proxy@master/index.js) 到左侧代码框 - `Save and deploy`


接着打开 [V2ray-core Releases](https://github.com/v2fly/v2ray-core/releases/) 找到最新版本：

![](https://cdn.jsdelivr.net/gh/Alvin9999/pac2/softimag/linux001.png)

然后找到对应系统和架构的压缩包，右键复制链接；到你部署好的 Github 文件加速里粘贴并下载

![](https://cdn.jsdelivr.net/gh/Alvin9999/pac2/softimag/linux002.png)

下载完成后进行解压

![](https://cdn.jsdelivr.net/gh/Alvin9999/pac2/softimag/linux003.png)

解压完成后需要将文件移动至指定目录下，创建一下文件夹，然后移动过去：

```bash
mkdir /usr/local/share/v2ray /usr/local/etc/v2ray
mv v2ray /usr/local/bin/v2ray
mv geoip.dat /usr/local/share/v2ray/geoip.dat
mv geosite.dat /usr/local/share/v2ray/geosite.dat
mv systemd/system/* /etc/systemd/system
```

手动安装到此就结束了

**配置 V2ray**

创建配置文件，然后进行编辑

```bash
vim /usr/local/etc/v2ray/config.json
```

配置文件这里提供一个进行参考，该配置为 Vless/Vmess + H2/WS + TLS，详细修改看下注释；也可以从你的 Windows 或移动客户端导出配置文件使用

```json
{
  "log": {
    "access": "/var/log/v2ray/access.log",
    "error": "/var/log/v2ray/error.log",
    "loglevel": "warning"
  },
  "inbounds": [
    {
      "tag": "socks",
      "port": 10808,
      "listen": "0.0.0.0",
      "protocol": "socks",
      "sniffing": {
        "enabled": true,
        "destOverride": [
          "http",
          "tls"
        ]
      },
      "settings": {
        "auth": "noauth",
        "udp": true
      }
    },
    {
      "tag": "http",
      "port": 10809,
      "listen": "0.0.0.0",
      "protocol": "http",
      "sniffing": {
        "enabled": true,
        "destOverride": [
          "http",
          "tls"
        ]
      },
      "settings": {
        "auth": "noauth",
        "udp": true
      }
    }
  ],
  "outbounds": [
    {
      "tag": "proxy",
      "protocol": "vless", // 可选 vless 或 vmess 与服务端一致
      "settings": {
        "vnext": [
          {
            "address": "address", // 域名或服务器 IP 与服务端一致
            "port": 443, // 如地址为域名则设置为 443 不是则为你设置的端口，与服务端一致
            "users": [
              {
                "id": "", // UUID 与服务端一致
                "alterId": 0, // 与服务端一致
                "email": "t@t.tt",
                "security": "auto", // 加密方式，与服务端一致
                "encryption": "none"
              }
            ]
          }
        ]
      },
      "streamSettings": {
        "network": "h2",// 可选 h2 和 ws，若服务端为 websocket 则设置为 ws
        "security": "tls",
        "tlsSettings": { 
          "allowInsecure": false,
          "serverName": "", // 域名或服务器 IP
          "alpn": [
            "h2" // 若使用 Nginx + Websocket 设置为 http/1.1
          ]
        },
        "httpSettings": { // websocket 设置为 wsSettings
          "path": "/path", // path 路径
          "host": [
            "" // 域名或 IP
          ]
        }
      }
    },
    {
      "tag": "direct",
      "protocol": "freedom",
      "settings": {}
    },
    {
      "tag": "block",
      "protocol": "blackhole",
      "settings": {
        "response": {
          "type": "http"
        }
      }
    }
  ],
  "dns": {
    "hosts": {
      "dns.google": "8.8.8.8"
    },
    "servers": [
      {
        "address": "223.5.5.5",
        "domains": [
          "geosite:cn"
        ],
        "expectIPs": [
          "geoip:cn"
        ]
      },
      "1.1.1.1",
      "8.8.8.8",
      "https://dns.google/dns-query"
    ]
  },
  "routing": {
    "domainStrategy": "IPIfNonMatch",
    "domainMatcher": "mph",
    "rules": [
      {
        "type": "field",
        "outboundTag": "block",
        "domain": [
          "geosite:category-ads-all" // 屏蔽广告域名
        ]
      },
      {
        "type": "field",
        "outboundTag": "direct",
        "domain": [
          "geosite:cn" // 国内域名直连
        ]
      },
      {
        "type": "field",
        "outboundTag": "direct",
        "ip": [
          "geoip:private", // 局域网直连
          "geoip:cn" // 国内 IP 直连
        ]
      }
    ]
  }
}
```

按照注释修改配置后删除注释，更多模板请移步 [V2ray-examples](https://github.com/v2fly/v2ray-examples)

修改完成后添加开机启动并启动 V2ray

```bash
systemctl enable v2ray
systemctl start v2ray
```

执行 `systemctl status v2ray` 可以查看进程，这里已经成功启动了：

![](https://cdn.jsdelivr.net/gh/Alvin9999/pac2/softimag/linux004.png)

- 更新最新发行的 geoip.dat 和 geosite.dat

```bash
bash <(curl -L https://raw.githubusercontent.com/v2fly/fhs-install-v2ray/master/install-dat-release.sh)
```

> 由于上文模板设置了 CN 地址直连以及屏蔽广告域名，建议每天执行一次该命令更新预定义域名列表文件，即 geoip.dat 和 geosite.dat 

- 移除 V2ray

```bash
bash <(curl -L https://raw.githubusercontent.com/v2fly/fhs-install-v2ray/master/install-release.sh) --remove
```

**代理设置**

代理参数应与配置文件保持一致，如果你是按照上文配置的话，应该设置为 socks 端口 10808，http 端口 10809

全局代理，如果使用 HTTP 端口设置为 10809

![](https://cdn.jsdelivr.net/gh/Alvin9999/pac2/softimag/linux005.png)

![](https://cdn.jsdelivr.net/gh/Alvin9999/pac2/softimag/linux006.png)


仅 Firefox 代理，如果使用 HTTP 端口设置为 10809

![](https://cdn.jsdelivr.net/gh/Alvin9999/pac2/softimag/linux007.png)

![](https://cdn.jsdelivr.net/gh/Alvin9999/pac2/softimag/linux008.png)

---

**安装 Xanmod 内核开启 BBRV3**

附加一个安装 Xanmod 开启 BBRV3 降低延迟，提高系统响应和性能。

Xanmod 内核目前只支持 X86 架构 CPU，且仅支持 Debian 系 如：Debian/Ubuntu

Xanmod 有四中内核，推荐安装 MAIN 和 LTS 内核；均有 4 个版本，根据 CPU 架构和指令集的不同，所安装的版本也不同。

**注意：** 以下操作建议切换至 root 用户进行

安装必要组件

```bash
apt update && apt install -y gnupg
```

注册 PGP 密钥

```bash
wget -qO - https://dl.xanmod.org/archive.key | gpg --dearmor -o /usr/share/keyrings/xanmod-archive-keyring.gpg
```

添加存储库

```bash
echo 'deb [signed-by=/usr/share/keyrings/xanmod-archive-keyring.gpg] http://deb.xanmod.org releases main' | tee /etc/apt/sources.list.d/xanmod-release.list
```

更新软件包

```bash
apt update
```

检测 CPU 支持版本

```bash
awk -f <(wget -qO- https://dl.xanmod.org/check_x86-64_psabi.sh)

# 输出结果
CPU supports x86-64-v4
```

一定要按照检测的结果进行安装，否则会导致进不去系统，无限卡引导界面；可以看到，我这里支持 **V4** 版本

接下来进行安装，这里我安装 MAIN 内核，如果安装 LTS 内核则修改命令为 `linux-xanmod-lts-x64v4`

```bash
apt install -y linux-xanmod-x64v4
```

安装完成后执行 `reboot` 重启使内核生效，完成后执行 `uname -r` 查看内核：

```bash
uname -r

# 输出结果
6.7.6-x64v4-xanmod1
```

执行以下命令开启 bbr3 及 fq_pie 算法，然后重启生效

```bash
cat > /etc/sysctl.conf << EOF
net.ipv4.tcp_congestion_control=bbr
net.core.default_qdisc=fq_pie
EOF
```

完整内核参数参考：

```bash
cat > /etc/sysctl.conf << EOF
vm.swappiness = 1
net.ipv4.tcp_congestion_control = bbr
net.core.default_qdisc = fq_pie
fs.file-max = 1000000
fs.inotify.max_user_instances = 8192
net.ipv4.tcp_syncookies = 1
net.ipv4.tcp_fin_timeout = 30
net.ipv4.tcp_tw_reuse = 1
net.ipv4.ip_local_port_range = 1024 65000
net.ipv4.tcp_max_syn_backlog = 16384
net.ipv4.tcp_max_tw_buckets = 6000
net.ipv4.route.gc_timeout = 100
net.ipv4.tcp_syn_retries = 1
net.ipv4.tcp_synack_retries = 1
net.core.somaxconn = 32768
net.core.netdev_max_backlog = 32768
net.ipv4.tcp_timestamps = 0
net.ipv4.tcp_max_orphans = 32768
EOF
```

在终端执行 `modinfo tcp_bbr` 可以查看 BBR3 状态：

```bash
name:           tcp_bbr
filename:       (builtin)
version:        3
description:    TCP BBR (Bottleneck Bandwidth and RTT)
license:        Dual BSD/GPL
file:           net/ipv4/tcp_bbr
author:         David Morley <morleyd@google.com>
author:         Arjun Roy <arjunroy@google.com>
author:         Kevin Yang <yyd@google.com>
author:         Yousuk Seung <ysseung@google.com>
author:         Priyaranjan Jha <priyarjha@google.com>
author:         Soheil Hassas Yeganeh <soheil@google.com>
author:         Yuchung Cheng <ycheng@google.com>
author:         Neal Cardwell <ncardwell@google.com>
author:         Van Jacobson <vanj@google.com>
```

[点我获取最新v2ray账号](https://github.com/Alvin9999/new-pac/wiki/v2ray%E5%85%8D%E8%B4%B9%E8%B4%A6%E5%8F%B7)


***

**四：高速机场(付费)**

[w1.v2free.cyou](https://w1.v2free.cyou/auth/register?code=UsUP)是海外人士运营的高速翻墙服务，2020年开始已稳定运行3年。支持Windows/MAC/iOS/安卓/Linux/路由器等各平台高速翻墙：解锁大多数流媒体（Netflix、TVB、HKTV、ViuTV等），1080P高清视频、4K高清视频秒开，超低延迟。任意套餐的高速节点都支持访问openAI ChatGPT。

节点位置有台湾、香港、韩国、日本、美国、新加坡等，付费套餐节点包括v2ray节点和SS节点。截至2023年9月14日，节点共100个左右。

试用套餐5元（5天）、月付套餐A 20元、月付套餐B 39元、月付套餐C 58元、年付套餐A 168元、年付套餐A2 218元等，[套餐购买](https://w1.v2free.cyou/auth/register?code=UsUP)

详细介绍及购买方法：https://github.com/Alvin9999/new-pac/wiki/V2free%E6%9C%BA%E5%9C%BA

有问题也可以问在线客服。

***

### 🌍 翻墙后推荐网站

🔍 **搜索类**：[Google](https://www.google.com)  
📰 **新闻类**：[动态网](http://dongtaiwang.com) | [大纪元](https://www.epochtimes.com/gb) | [阿波罗新闻网](https://www.aboluowang.com) | [禁书网](https://www.bannedbook.org/bbook.php)  
📺 **视频类**：[YouTube](https://www.youtube.com) | [干净世界](https://www.ganjing.com/zh-CN) | [新唐人电视台](https://www.ntdtv.com)  
🌐 **社交类**：[X(推特)](https://x.com/)  
📻 **广播电台类**：[希望之声](https://www.soundofhope.org)  
🎨 **文化艺术类**：[神韵](https://zh-cn.shenyun.org/what-is-shen-yun) | [神韵作品](https://www.shenyuncreations.com/zh-CN)  
📚 **百科类**：[维基百科](https://zh.wikipedia.org/wiki/Wikipedia:%E9%A6%96%E9%A1%B5)  
🤖 **AI 类**：[ChatGPT](https://chatgpt.com/) | [DuckDuckGo-AIChat](https://duckduckgo.com/?q=DuckDuckGo+AI+Chat&ia=chat&duckai=1) | [Grok](https://grok.com/) | [Gemini](https://gemini.google.com/app) | [Copilot](https://copilot.microsoft.com/)  | [DeepAI](https://deepai.org/)


**▶️ YouTube频道推荐**

[文昭谈古论今](https://www.youtube.com/@wenzhaoofficial/videos) | [时事金扫描](https://www.youtube.com/@jinsaomiao/videos)  | [新唐人电视台](https://www.youtube.com/@NTDCHINESE/videos)  | [天亮论政](https://www.youtube.com/@TianliangZhang/streams)   | [新闻最嘲点姜光宇](https://www.youtube.com/@MrFunnyNewsJGY/videos)     |   [Leonard](https://www.youtube.com/channel/UC1mx_wcSHtfpLk5N_zY0TRg/videos)   |   [人民报](https://www.youtube.com/@renminbao1/videos)  | [文昭思绪飞扬](https://www.youtube.com/channel/UCTu_hTaVf3DJMpMIyOAq2Ew/videos)  | [信不信由你](https://www.youtube.com/@xbxynfun/videos) | [晨曦晓屋](https://www.youtube.com/@chenxixiaowu/videos)


**📺 视频推荐**

- [纪录片《江油事件》](https://www.youtube.com/watch?v=7qjZ89NSwYs)
- [EVP灵界追凶成真，于朦胧三退后登临仙界](https://www.youtube.com/watch?v=o14LuCbHlYY)
- [于朦胧托梦，EVP灵界低语，跨海死亡威胁！修行者灵界所见，黑龙吐黑气笼罩中国](https://www.youtube.com/watch?v=WUNiyUFSBkk)
- [1989六四事件:广场备忘录-BBC News 中文](https://www.youtube.com/watch?v=ExqqdUXXdgA&ab_channel=BBCNews%E4%B8%AD%E6%96%87)
- [第51届哥伦布国际电影电视节荣誉奖——《伪火》](http://cn.ntdtv.com/gb/2014/01/07/a24016.html) 
- [关于台湾的5大真相](https://www.youtube.com/watch?v=O2hbHbdYG2w&ab_channel=Leonard)
- [《九评》历史真相系列纪录片](https://www.ntdtv.com/gb/2023/02/04/a103641795.html)
- [北宋预言《梅花诗》](https://www.ganjingworld.com/zh-CN/video/1h1avcli4jj3fuuswOXnh1ULh1pc1c)
- [“三阿哥”的戏剧人生（上）](https://www.ntdtv.com/gb/2021/02/12/a103052600.html)
- [“三阿哥”的戏剧人生（中）](https://www.ntdtv.com/gb/2021/02/25/a103061565.html)
- [“三阿哥”的戏剧人生（下）](https://www.ntdtv.com/gb/2021/03/24/a103080241.html)

**📺 神韵视频推荐**

- [2026神韵晚会预告片](https://www.shenyuncreations.com/zh-CN/video/_video_67f730a0899c4920875572a35e7158f6/Shen-Yun-2026-Official-Trailer)
- [神韵晚会观众反馈(2024)](https://www.shenyuncreations.com/zh-CN/video/_video_6315b8f544de40ee95975bfff2e2d966/Shen-Yun-Audience-Reviews-2024?pid=up-next)
- [关于神韵的五个事实](https://www.shenyuncreations.com/zh-CN/video/_video_6383b459b549440897914760fe302331/5-Things-About-Shen-Yun-You-Probably-Didnt-Know?pid=up-next)
- [如何炼就神韵制作部](https://www.shenyuncreations.com/zh-CN/video/_video_a81c6d107bc242299e1779afb3f2ae9e/What-Does-It-Take-to-be-a-Shen-Yun-Production-Member?pid=p_QN0mwWlwQQWV&view=)
- [神韵领舞演员专访-王琛](https://www.shenyuncreations.com/zh-CN/video/_video_83840b81df8a4aaeae36addd762cd715/Meet-Principal-Dancer-Angelia-Wang?pid=p_Q3bw9EA4TyKu&view=)
- [神韵艺术团简介](https://www.shenyuncreations.com/zh-CN/video/_video_98e3a94cfcda495e9364572c3481f938/Shen-Yun-Performing-Arts-Intro?pid=up-next)
- [神韵艺术家的摇篮—飞天大学剪影](https://www.shenyuncreations.com/zh-CN/video/_video_d02cce6f428843d3bafa1acf596d6f22/Student-Life-at-Fei-Tian-College?pid=p_EVJnxzchTYmh&view=)


***

有问题可以发邮件至海外邮箱rebeccalane27@gmail.com