# 声明 / NOTICE
本页面所提供的所有服务均为实验性用途，我们**不作任何保证**，**特别是连接速度以及可用性上的保证**。同时，我们严格禁止任何个人或组织将其用于任何形式的商业用途。请在遵守中华人民共和国和美利坚众合国法律的前提下使用。**使用我们的服务即视为您承认并同意本条款**。  
All services provided on this page are for experimental purposes only. We provide them **WITHOUT ANY WARRANTY**, **ESPECIALLY WARRANTY OF CONNECTION SPEED OR AVAILABILITY**. Commercial use of any kind is also prohibited. Your usage must obey the law of United States and People's Republic of China. **BY USING OUR SERVICE YOU ACKNOWLEDGE AND AGREE TO FOLLOW THIS CLAUSE**.

所有服务皆由 @lrinQVQ 维护（[Telegram](https://t.me/lrinQVQ)/[GitHub](https://github.com/lrinQVQ)）。我们欢迎一切适当的反馈，但请注意我们无法及时回复或处理。  
All services are maintained by @lrinQVQ ([Telegram](https://t.me/lrinQVQ)/[GitHub](https://github.com/lrinQVQ)). Proper feedback is welcomed, but please keep in mind that we might be unable to respond or process them in time.

## [shadowsocks](https://shadowsocks.org)
**服务器禁止ICMP报文(也就是俗称的ping指令),如需测试延迟请使用tcpping/hping3测试2333端口延迟**。                            
**Server ban ICMP messages (also known as Ping instructions), for testing delay use tcpping / hping3 test 2333 port delay**.

**注意**：下面的配置中均默认启用了 `simple-obfs` 插件，请确保您已安装（[Windows](https://github.com/shadowsocks/simple-obfs/releases)/[Android](https://play.google.com/store/apps/details?id=com.github.shadowsocks.plugin.obfs_local)），否则请自行禁用（不建议）。  
插件参数中不包含 `obfs-host` 部分，您需要自行填写。  
**NOTE**: This configuration enables the `simple-obfs` plugin by default, so make sure it is installed on your system ([Windows](https://github.com/shadowsocks/simple-obfs/releases)/[Android](https://play.google.com/store/apps/details?id=com.github.shadowsocks.plugin.obfs_local)); otherwise please disable it (not recommended).  
You'll also have to fill in the `obfs-host` part in plugin's configuration.
### 第一组配置 / Server 1
**服务器升级维护中，暂不可用。This server is currently under maintenance.**  
![](https://user-images.githubusercontent.com/30754849/35733333-f1386342-0857-11e8-995f-dbe69c825b8c.png)
```
{
    "server":"107.175.215.211",
    "server_port":2333,
    "password":"googlehosts",
    "method":"chacha20-ietf-poly1305",
    "plugin": "obfs-local",
    "plugin_opts": "obfs=tls"
}
```
```
{
    "server":"107.175.215.211",
    "server_port":2334,
    "password":"googlehosts",
    "method":"chacha20-ietf-poly1305",
    "plugin": "obfs-local",
    "plugin_opts": "obfs=http"
}
```

### 第二组配置 / Server 2
**服务器升级维护中，暂不可用。This server is currently under maintenance.**  
![](https://user-images.githubusercontent.com/30754849/35733464-7ea13fa6-0858-11e8-8524-ad979daa3f3d.png)
```
{
    "server":"172.245.229.61",
    "server_port":2333,
    "password":"googlehosts",
    "method":"chacha20-ietf-poly1305",
    "plugin": "obfs-local",
    "plugin_opts": "obfs=tls"
}
```
```
{
    "server":"172.245.229.61",
    "server_port":2334,
    "password":"googlehosts",
    "method":"chacha20-ietf-poly1305",
    "plugin": "obfs-local",
    "plugin_opts": "obfs=http"
}
```

## Telegram 专用 SOCKS5 代理 / SOCKS5 Proxies for Telegram
[socks5-1]: https://t.me/socks?server=23.95.9.4&port=2333&user=googlehosts&pass=socks5
[socks5-2]: https://t.me/socks?server=23.95.44.53&port=2333&user=googlehosts&pass=socks5
[socks5-3]: https://t.me/socks?server=107.174.205.58&port=2333&user=googlehosts&pass=socks5
[socks5-4]: https://t.me/socks?server=173.44.213.59&port=2333&user=googlehosts&pass=socks5
[socks5-5]: https://t.me/socks?server=107.174.203.60&port=2333&user=googlehosts&pass=socks5
[socks5-6]: https://t.me/socks?server=45.124.64.82&port=2333&user=googlehosts&pass=socks5
[socks5-7]: https://t.me/socks?server=185.122.58.249&port=2333&user=googlehosts&pass=socks5
[socks5-8]: https://t.me/socks?server=107.175.215.211&port=2333&user=googlehosts&pass=socks5
**注意**：这些代理只能用于访问 Telegram，无法用于访问其他服务（服务器已作出限制）。  
**NOTE**: These proxies are only designed for Telegram and are NOT for any other uses (server-side restrictions applied).  

### 第一组配置 / Server 1
**服务器升级维护中，暂不可用。This server is currently under maintenance.**  
~~[点此自动设置 / Click here to configure automatically][socks5-1]~~
> ~~服务器/服务器地址（Server/Hostname）：23.95.9.4  
  端口（Port）：2333  
  用户名（Username）：googlehosts  
  密码（Password）：socks5~~

### 第二组配置 / Server 2
**服务器升级维护中，暂不可用。This server is currently under maintenance.**  
~~[点此自动设置 / Click here to configure automatically][socks5-2]~~
> ~~服务器/服务器地址（Server/Hostname）：23.95.44.53  
  端口（Port）：2333  
  用户名（Username）：googlehosts  
  密码（Password）：socks5~~

### 第三组配置 / Server 3
**服务器升级维护中，暂不可用。This server is currently under maintenance.**  
~~[点此自动设置 / Click here to configure automatically][socks5-3]~~
> ~~服务器/服务器地址（Server/Hostname）：107.174.205.58  
  端口（Port）：2333
  用户名（Username）：googlehosts  
  密码（Password）：socks5~~

### 第四组配置 / Server 4
**服务器升级维护中，暂不可用。This server is currently under maintenance.**  
~~[点此自动设置 / Click here to configure automatically][socks5-4]~~
> ~~服务器/服务器地址（Server/Hostname）：173.44.213.59  
  端口（Port）：2333  
  用户名（Username）：googlehosts  
  密码（Password）：socks5~~

### 第五组配置 / Server 5
**服务器升级维护中，暂不可用。This server is currently under maintenance.**  
~~[点此自动设置 / Click here to configure automatically][socks5-5]~~
> ~~服务器/服务器地址（Server/Hostname）：107.174.203.60  
  端口（Port）：2333  
  用户名（Username）：googlehosts  
  密码（Password）：socks5~~

### 第六组配置 / Server 6
#### 为中国大陆用户优化 / Optimized for mainland Chinese users
**服务器升级维护中，暂不可用。This server is currently under maintenance.**  
~~[点此自动设置 / Click here to configure automatically][socks5-6]~~
> ~~服务器/服务器地址（Server/Hostname）：45.124.64.82  
  端口（Port）：2333  
  用户名（Username）：googlehosts  
  密码（Password）：socks5~~

### 第七组配置 / Server 7
#### 为伊朗用户优化 / Optimized for Iranian users
**服务器升级维护中，暂不可用。This server is currently under maintenance.**  
~~[点此自动设置 / Click here to configure automatically][socks5-7]~~
> ~~服务器/服务器地址（Server/Hostname）：185.122.58.249  
  端口（Port）：2333  
  用户名（Username）：googlehosts  
  密码（Password）：socks5~~

### 第八组配置 / Server 8
**服务器升级维护中，暂不可用。This server is currently under maintenance.**  
~~[点此自动设置 / Click here to configure automatically][socks5-8]~~
> ~~服务器/服务器地址（Server/Hostname）：107.175.215.211  
  端口（Port）：2333  
  用户名（Username）：googlehosts  
  密码（Password）：socks5~~
