# 声明 / NOTICE
本页面所提供的所有服务均为实验性用途，我们**不作任何保证**，**特别是连接速度以及可用性上的保证**。同时，我们严格禁止任何个人或组织将其用于任何形式的商业用途。请在遵守中华人民共和国和美利坚众合国法律的前提下使用。**使用我们的服务即视为您承认并同意本条款**。  
All services provided on this page are for experimental purposes only. We provide them **WITHOUT ANY WARRANTY**, **ESPECIALLY WARRANTY OF CONNECTION SPEED OR AVAILABILITY**. Commercial use of any kind is also prohibited. Your usage must obey the law of United States and People's Republic of China. **BY USING OUR SERVICE YOU ACKNOWLEDGE AND AGREE TO FOLLOW THIS CLAUSE**.

所有服务皆由@lrinQVQ维护（[Telegram](https://t.me/lrinQVQ)/[GitHub](https://github.com/lrinQVQ)）。我们欢迎一切适当的反馈，但请注意我们无法及时回复或处理。  
All services are maintained by @lrinQVQ ([Telegram](https://t.me/lrinQVQ)/[GitHub](https://github.com/lrinQVQ)). Proper feedback is welcomed, but please keep in mind that we might be unable to respond or process them in time.

## 防污染DNS / Anti-pollution DNS
### 注意 / NOTE
- 部分地区的移动用户可能完全无法将其作为系统DNS（因为绝大多数系统只会使用UDP 53端口进行通讯）。如果您有本地DNS客户端并且支持端口设置，您可以尝试改用2333端口进行通讯。  
CMCC users are likely unable to use it in system DNS settings, since most systems uses UDP port 53. If you have a local DNS client which can specify ports, see if you're lucky on port 2333.
- 我们所有的解析结果均为权威结果，这意味着本DNS不会“自带翻墙功能”。 
All results are authoritative, this means we do NOT provide proxy services with our DNS. 
- 本DNS使用的上游分别为119.29.29.29（中国大陆境内）和 8.8.8.8（其他地区），并且支持EDNS 和 DNSSEC。  
We use 119.29.29.29 (for sites in mainland China) and 8.8.8.8 (for rest of them) as our sources. We also support EDNS and DNSSEC.

> 主要服务器（Main server）：140.143.226.193  
  备用服务器（Backup server）：120.132.13.50

## [shadowsocks](https://shadowsocks.org)
### 注意 / NOTE
- 服务器禁止ICMP报文（也就是`ping`命令），如需测试延迟，请使用`tcpping`或`hping3`测试。  
All servers do not accept ICMP messages (a.k.a. the `ping` command). For latency tests please use `tcpping` or `hping3` instead.
- 所有服务器均兼容Google Jigsaw出品的[Outline](https://s3.amazonaws.com/outline-vpn/index.html)客户端，请直接复制二维码下方的Access Key（以 `ss://` 开头）即可使用。如果您使用官方shadowsocks客户端，我们仍建议您扫描二维码，因为Access Key中不含混淆插件的配置。  
All servers are compatible with [Outline](https://s3.amazonaws.com/outline-vpn/index.html) app by Google Jigsaw, just copy the access key (starting with `ss://`) under the QR code and you should be good to go. If you're using official shadowsocks clients, we still recommend the QR code instead, as access keys doesn't contain configurations to the obfuscation plugin.
- 下面的配置中均默认启用了 `simple-obfs` 插件，请确保您已安装（[Windows](https://github.com/shadowsocks/simple-obfs/releases)/[Android](https://play.google.com/store/apps/details?id=com.github.shadowsocks.plugin.obfs_local)），否则请自行禁用（不建议）。    
This configuration enables the `simple-obfs` plugin by default, make sure it is installed on your system ([Windows](https://github.com/shadowsocks/simple-obfs/releases)/[Android](https://play.google.com/store/apps/details?id=com.github.shadowsocks.plugin.obfs_local)); otherwise please disable it (not recommended).  
### 第一组配置 / Server 1
**针对联通/移动优化 Optimized for China Unicom / China Mobile**
```
{
    "server":"ss-1.googlehosts.org",
    "server_port":2333,
    "password":"googlehosts",
    "method":"chacha20-ietf-poly1305",
    "plugin": "obfs-local",
    "plugin_opts": "obfs=tls;obfs-host=usa.baidu.com"
}
```
![](https://user-images.githubusercontent.com/12861134/41191763-a833c28a-6c26-11e8-95de-16d9bcea6d8d.png)  
Outline `ss://Y2hhY2hhMjAtaWV0Zi1wb2x5MTMwNTpnb29nbGVob3N0cw@ss-1.googlehosts.org:2333`
```
{
    "server":"ss-1.googlehosts.org",
    "server_port":2334,
    "password":"googlehosts",
    "method":"chacha20-ietf-poly1305",
    "plugin": "obfs-local",
    "plugin_opts": "obfs=http;obfs-host=usa.baidu.com"
}
```
![](https://user-images.githubusercontent.com/12861134/41191836-f6dc15f8-6c27-11e8-9378-0dbbfea29290.png)  
Outline `ss://Y2hhY2hhMjAtaWV0Zi1wb2x5MTMwNTpnb29nbGVob3N0cw@ss-1.googlehosts.org:2334`

### 第二组配置 / Server 2
**针对电信/联通优化 Optimized for China Telecom / China Unicom**
```
{
    "server":"ss-2.googlehosts.org",
    "server_port":2333,
    "password":"googlehosts",
    "method":"chacha20-ietf-poly1305",
    "plugin": "obfs-local",
    "plugin_opts": "obfs=tls;obfs-host=usa.baidu.com"
}
```
![](https://user-images.githubusercontent.com/12861134/41191954-8c8965c8-6c29-11e8-884d-cd31ad49fe58.png)  
Outline `ss://Y2hhY2hhMjAtaWV0Zi1wb2x5MTMwNTpnb29nbGVob3N0cw@ss-2.googlehosts.org:2333`
```
{
    "server":"ss-2.googlehosts.org",
    "server_port":2334,
    "password":"googlehosts",
    "method":"chacha20-ietf-poly1305",
    "plugin": "obfs-local",
    "plugin_opts": "obfs=http;obfs-host=usa.baidu.com"
}
```
![](https://user-images.githubusercontent.com/12861134/41191994-56ce8f5c-6c2a-11e8-80fb-b83ab5764bb2.png)  
Outline `ss://Y2hhY2hhMjAtaWV0Zi1wb2x5MTMwNTpnb29nbGVob3N0cw@ss-2.googlehosts.org:2334`

### 第三组配置 / Server 3
**针对电信优化 Optimized for China Telecom**  
```
{
    "server":"ss-3.googlehosts.org",
    "server_port":2333,
    "password":"googlehosts",
    "method":"chacha20-ietf-poly1305",
    "plugin": "obfs-local",
    "plugin_opts": "obfs=tls;obfs-host=usa.baidu.com"
}
```
![](https://user-images.githubusercontent.com/12861134/41192143-463afad4-6c2c-11e8-99e6-1bbb6a44c3c0.png)  
Outline `ss://Y2hhY2hhMjAtaWV0Zi1wb2x5MTMwNTpnb29nbGVob3N0cw@ss-3.googlehosts.org:2333`
```
{
    "server":"ss-3.googlehosts.org",
    "server_port":2334,
    "password":"googlehosts",
    "method":"chacha20-ietf-poly1305",
    "plugin": "obfs-local",
    "plugin_opts": "obfs=http;obfs-host=usa.baidu.com"
}
```
![](https://user-images.githubusercontent.com/30754849/37476016-01a9c9ce-28af-11e8-8a91-6c8b750d1853.png)  
Outline `ss://Y2hhY2hhMjAtaWV0Zi1wb2x5MTMwNTpnb29nbGVob3N0cw@ss-3.googlehosts.org:2334`

## Telegram专用SOCKS5代理 / SOCKS5 Proxies for Telegram
[socks5-1]: https://t.me/socks?server=tgsocks5-1.googlehosts.org&port=2333&user=googlehosts&pass=socks5
[socks5-2]: https://t.me/socks?server=tgsocks5-2.googlehosts.org&port=2333&user=googlehosts&pass=socks5
[socks5-3]: https://t.me/socks?server=tgsocks5-3.googlehosts.org&port=2333&user=googlehosts&pass=socks5
[socks5-4]: https://t.me/socks?server=tgsocks5-4.googlehosts.org&port=2333&user=googlehosts&pass=socks5
[socks5-5]: https://t.me/socks?server=tgsocks5-5.googlehosts.org&port=2333&user=googlehosts&pass=socks5
[socks5-6]: https://t.me/socks?server=tgsocks5-6.googlehosts.org&port=2333&user=googlehosts&pass=socks5
[socks5-8]: https://t.me/socks?server=pending&port=2333&user=googlehosts&pass=socks5
[socks5-9]: https://t.me/socks?server=tgsocks5-9.googlehosts.org&port=2333&user=googlehosts&pass=socks5
**注意**：这些代理只能用于访问Telegram，无法用于访问其他服务（服务器已作出限制）。  
**NOTE**: These proxies are only designed for Telegram and are NOT for any other uses (server-side restrictions applied).  

### 第一组配置 / Server 1
[点此自动设置 / Click here to configure automatically][socks5-1]
> 服务器/服务器地址（Server/Hostname）：tgsocks5-1.googlehosts.org  
  端口（Port）：2333  
  用户名（Username）：googlehosts  
  密码（Password）：socks5  

### 第二组配置 / Server 2
[点此自动设置 / Click here to configure automatically][socks5-2]
> 服务器/服务器地址（Server/Hostname）：tgsocks5-2.googlehosts.org  
  端口（Port）：2333  
  用户名（Username）：googlehosts  
  密码（Password）：socks5  

### 第三组配置 / Server 3
[点此自动设置 / Click here to configure automatically][socks5-3]
> 服务器/服务器地址（Server/Hostname）：tgsocks5-3.googlehosts.org  
  端口（Port）：2333  
  用户名（Username）：googlehosts  
  密码（Password）：socks5  

### 第四组配置 / Server 4
[点此自动设置 / Click here to configure automatically][socks5-4]
> 服务器/服务器地址（Server/Hostname）：tgsocks5-4.googlehosts.org  
  端口（Port）：2333  
  用户名（Username）：googlehosts  
  密码（Password）：socks5  

### 第五组配置 / Server 5
[点此自动设置 / Click here to configure automatically][socks5-5]
> 服务器/服务器地址（Server/Hostname）：tgsocks5-5.googlehosts.org  
  端口（Port）：2333  
  用户名（Username）：googlehosts  
  密码（Password）：socks5  

### 第六组配置 / Server 6
#### 为中国大陆用户优化 / Optimized for mainland Chinese users
[点此自动设置 / Click here to configure automatically][socks5-6]
> 服务器/服务器地址（Server/Hostname）：tgsocks5-6.googlehosts.org  
  端口（Port）：2333  
  用户名（Username）：googlehosts  
  密码（Password）：socks5

### 第七组配置 / Server 7
#### 为伊朗用户优化 / Optimized for Iranian users
> 服务器/服务器地址（Server/Hostname）：HTTP代理 (HTTP PROXY)：185.122.58.249  
  端口（Port）：80

### 第八组配置 / Server 8
**此服务器目前已退休。This server has retired.** 

### 第九组配置 / Server 9
#### 为俄罗斯用户优化 / Optimized for Russian users
[点此自动设置 / Click here to configure automatically][socks5-9]
> 服务器/服务器地址（Server/Hostname）：tgsocks5-9.googlehosts.org  
  端口（Port）：2333  
  用户名（Username）：googlehosts  
  密码（Password）：socks5