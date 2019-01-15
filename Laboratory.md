# NOTICE
All services provided on this page are for experimental purposes only. We provide them **WITHOUT ANY WARRANTY**, **ESPECIALLY WARRANTY OF CONNECTION SPEED OR AVAILABILITY**. Commercial use of any kind is also prohibited. Your usage must obey the law of United States and People's Republic of China. **BY USING OUR SERVICE YOU ACKNOWLEDGE AND AGREE TO FOLLOW THIS CLAUSE**.

All services are maintained by @lrinQVQ ([Telegram](https://t.me/lrinQVQ)/[GitHub](https://github.com/lrinQVQ)). Proper feedback is welcomed, but please keep in mind that we might be unable to respond or process them in time.

## Anti-pollution DNS
### NOTE
- CMCC users are likely unable to use it in system DNS settings, since most systems uses UDP port 53. If you have a local DNS client which can specify ports, see if you're lucky on port 2333.
- All results are authoritative, this means we do NOT provide proxy services with our DNS. 
- We use 119.29.29.29 (for sites in mainland China) and 8.8.8.8 (for rest of them) as our sources. We also support EDNS and DNSSEC.

> Main server：140.143.226.193  
  Backup server：120.132.13.50

## [shadowsocks](https://shadowsocks.org)
### NOTE
- All servers do not accept ICMP messages (a.k.a. the `ping` command). For latency tests please use `tcpping` or `hping3` instead.
- All servers are compatible with [Outline](https://s3.amazonaws.com/outline-vpn/index.html) app by Google Jigsaw, just copy the access key (starting with `ss://`) under the QR code and you should be good to go. If you're using official shadowsocks clients, we still recommend the QR code instead, as access keys doesn't contain configurations to the obfuscation plugin.
- These configurations are enables separately  `v2ray-plugin` and `kcptun` plugin, make sure it is installed on your system (v2ray-plugin:[Windows](https://github.com/shadowsocks/v2ray-plugin/releases)/[Android](https://play.google.com/store/apps/details?id=com.github.shadowsocks.plugin.v2ray) kcptun:[Windows](https://github.com/shadowsocks/kcptun/releases)/[Android](https://play.google.com/store/apps/details?id=com.github.shadowsocks.plugin.kcptun)), otherwise please disable it (not recommended).  
- All servers are CN2 GT lines  
### Server 1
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

### Server 2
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

### Server 3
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
![](https://user-images.githubusercontent.com/12861134/41192150-6c053fb8-6c2c-11e8-8d72-335dad9a56fb.png)  
Outline `ss://Y2hhY2hhMjAtaWV0Zi1wb2x5MTMwNTpnb29nbGVob3N0cw@ss-3.googlehosts.org:2334`

## SOCKS5 Proxies for Telegram
[socks5-1]: https://t.me/socks?server=tg-1.googlehosts.org&port=2334&user=googlehosts&pass=socks5
[socks5-2]: https://t.me/socks?server=tg-2.googlehosts.org&port=2334&user=googlehosts&pass=socks5
[socks5-3]: https://t.me/socks?server=tg-3.googlehosts.org&port=2334&user=googlehosts&pass=socks5
[socks5-4]: https://t.me/socks?server=tg-4.googlehosts.org&port=2334&user=googlehosts&pass=socks5
[socks5-5]: https://t.me/socks?server=tg-5.googlehosts.org&port=2334&user=googlehosts&pass=socks5
[socks5-6]: https://t.me/socks?server=tg-6.googlehosts.org&port=2334&user=googlehosts&pass=socks5
[socks5-7]: https://t.me/socks?server=tg-7.googlehosts.org&port=2334&user=googlehosts&pass=socks5
[socks5-8]: https://t.me/socks?server=tg-8.googlehosts.org&port=2334&user=googlehosts&pass=socks5
[socks5-9]: https://t.me/socks?server=tg-9.googlehosts.org&port=2334&user=googlehosts&pass=socks5
[mtp-1]: https://t.me/proxy?server=tg-1.googlehosts.org&port=2335&secret=11420F158FF9E8453BD7D082E2CDCEEA
[mtp-2]: https://t.me/proxy?server=tg-2.googlehosts.org&port=2335&secret=11420F158FF9E8453BD7D082E2CDCEEA
[mtp-3]: https://t.me/proxy?server=tg-3.googlehosts.org&port=2335&secret=11420F158FF9E8453BD7D082E2CDCEEA
[mtp-4]: https://t.me/proxy?server=tg-4.googlehosts.org&port=2335&secret=11420F158FF9E8453BD7D082E2CDCEEA
[mtp-5]: https://t.me/proxy?server=tg-5.googlehosts.org&port=2335&secret=11420F158FF9E8453BD7D082E2CDCEEA
[mtp-6]: https://t.me/proxy?server=tg-6.googlehosts.org&port=2335&secret=11420F158FF9E8453BD7D082E2CDCEEA
[mtp-7]: https://t.me/proxy?server=tg-7.googlehosts.org&port=2335&secret=11420F158FF9E8453BD7D082E2CDCEEA
[mtp-8]: https://t.me/proxy?server=tg-8.googlehosts.org&port=2335&secret=11420F158FF9E8453BD7D082E2CDCEEA
[mtp-9]: https://t.me/proxy?server=tg-9.googlehosts.org&port=2335&secret=11420F158FF9E8453BD7D082E2CDCEEA

**NOTE**: These proxies are only designed for Telegram and are NOT for any other uses (server-side restrictions applied).  

### Server 1
#### SOCKS5
[Click here to configure automatically][socks5-1]
> Server/Hostname:  tg-1.googlehosts.org  
  Port:2334  
  Username:googlehosts  
  Password:socks5  

#### Mtprotoproxy
[Click here to configure automatically][mtp-1]
> Server/Hostname： tg-1.googlehosts.org  
  Port：2335  
  Secret:11420F158FF9E8453BD7D082E2CDCEEA  

### Server 2
#### SOCKS5
[Click here to configure automatically][socks5-2]
> Server/Hostname:  tg-2.googlehosts.org  
  Port:2334  
  Username:googlehosts  
  Password:socks5  

#### Mtprotoproxy
[Click here to configure automatically][mtp-2]
> Server/Hostname： tg-2.googlehosts.org  
  Port：2335  
  Secret:11420F158FF9E8453BD7D082E2CDCEEA  

### Server 3
#### SOCKS5
[Click here to configure automatically][socks5-3]
> Server/Hostname:  tg-3.googlehosts.org  
  Port:2334  
  Username:googlehosts  
  Password:socks5  

#### Mtprotoproxy
[Click here to configure automatically][mtp-3]
> Server/Hostname： tg-3.googlehosts.org  
  Port：2335  
  Secret:11420F158FF9E8453BD7D082E2CDCEEA  

### Server 4
#### SOCKS5
[Click here to configure automatically][socks5-4]
> Server/Hostname:  tg-4.googlehosts.org  
  Port:2334  
  Username:googlehosts  
  Password:socks5  

#### Mtprotoproxy
[Click here to configure automatically][mtp-4]
> Server/Hostname： tg-4.googlehosts.org  
  Port：2335  
  Secret:11420F158FF9E8453BD7D082E2CDCEEA  

### Server 5
#### SOCKS5
[Click here to configure automatically][socks5-5]
> Server/Hostname:  tg-5.googlehosts.org  
  Port:2334  
  Username:googlehosts  
  Password:socks5  

#### Mtprotoproxy
[Click here to configure automatically][mtp-5]
> Server/Hostname： tg-5.googlehosts.org  
  Port：2335  
  Secret:11420F158FF9E8453BD7D082E2CDCEEA  

### Server 6
#### Optimized for mainland Chinese users
###### SOCKS5
[Click here to configure automatically][socks5-6]
> Server/Hostname:  tg-6.googlehosts.org  
  Port:2334  
  Username:googlehosts  
  Password:socks5  

###### Mtprotoproxy
[Click here to configure automatically][mtp-6]
> Server/Hostname： tg-6.googlehosts.org  
  Port：2335  
  Secret:11420F158FF9E8453BD7D082E2CDCEEA  

### Server 7
#### Optimized for mainland Chinese users
###### SOCKS5
[Click here to configure automatically][socks5-6]
> Server/Hostname:  tg-7.googlehosts.org  
  Port:2334  
  Username:googlehosts  
  Password:socks5  

###### Mtprotoproxy
[Click here to configure automatically][mtp-7]
> Server/Hostname： tg-7.googlehosts.org  
  Port：2335  
  Secret:11420F158FF9E8453BD7D082E2CDCEEA  

### Server 8
#### Optimized for Iranian users
###### Mtprotoproxy
[Click here to configure automatically][mtp-8]
> Server/Hostname： tg-8.googlehosts.org  
  Port：2335  
  Secret:11420F158FF9E8453BD7D082E2CDCEEA  

### Server 9
#### Optimized for Iranian users
###### Mtprotoproxy
[Click here to configure automatically][mtp-9]  
> Server/Hostname： tg-9.googlehosts.org  
  Port：2335  
  Secret:11420F158FF9E8453BD7D082E2CDCEEA  