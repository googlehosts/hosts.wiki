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

## [Shadowsocks](https://shadowsocks.org) Proxies
### NOTE
- All servers do not accept ICMP messages (a.k.a. the `ping` command). For latency tests please use `tcpping` or `hping3` instead.
- All servers are compatible with [Outline](https://s3.amazonaws.com/outline-vpn/index.html) app by Google Jigsaw, just copy the access key (starting with `ss://`) under the QR code and you should be good to go. If you're using official shadowsocks clients, we still recommend the QR code instead, as access keys doesn't contain configurations to the obfuscation plugin.
- These configurations are enables separately  `v2ray-plugin` and `kcptun` plugin, make sure it is installed on your system (v2ray-plugin:[Windows](https://github.com/shadowsocks/v2ray-plugin/releases)/[Android](https://play.google.com/store/apps/details?id=com.github.shadowsocks.plugin.v2ray) kcptun:[Windows](https://github.com/shadowsocks/kcptun/releases)/[Android](https://play.google.com/store/apps/details?id=com.github.shadowsocks.plugin.kcptun)), otherwise please disable it (not recommended).  
- All servers are CN2 GT lines  
### Server List 
#### TLS Obfuscation
| Servers | JSON Data | Shadowsocks Links |
|  :-:  |    ---   |       :-:       |
| SS-1 | <pre>{<br/>    "server":"ss-1.googlehosts.org",<br/>    "server_port":2333,<br/>    "password":"googlehosts",<br/>    "method":"chacha20-ietf-poly1305",<br/>    "plugin": "obfs-local",<br/>    "plugin_opts": "obfs=tls;obfs-host=usa.baidu.com"<br/>}</pre> | Shadowsocks: [Click for QR Code](https://user-images.githubusercontent.com/12861134/41191763-a833c28a-6c26-11e8-95de-16d9bcea6d8d.png) <br/>`ss://Y2hhY2hhMjAtaWV0Zi1wb2x5MTMwNTpnb29nbGVob3N0cw@ss-1.googlehosts.org:2333?plugin=obfs-local%3Bobfs%3Dtls%3Bobfs-host%3Dusa.baidu.com#GH%20SERVER%201%20TLS` <br/> |
| SS-2 | <pre>{<br/>    "server":"ss-2.googlehosts.org",<br/>    "server_port":2333,<br/>    "password":"googlehosts",<br/>    "method":"chacha20-ietf-poly1305",<br/>    "plugin": "obfs-local",<br/>    "plugin_opts": "obfs=tls;obfs-host=usa.baidu.com"<br/>}</pre> | Shadowsocks: [Click for QR Code](https://user-images.githubusercontent.com/12861134/41191954-8c8965c8-6c29-11e8-884d-cd31ad49fe58.png) <br/>`ss://Y2hhY2hhMjAtaWV0Zi1wb2x5MTMwNTpnb29nbGVob3N0cw@ss-2.googlehosts.org:2333?plugin=obfs-local%3Bobfs%3Dtls%3Bobfs-host%3Dusa.baidu.com#GH%20SERVER%202%20TLS` <br/> |
| SS-3 | <pre>{<br/>    "server":"ss-3.googlehosts.org",<br/>    "server_port":2333,<br/>    "password":"googlehosts",<br/>    "method":"chacha20-ietf-poly1305",<br/>    "plugin": "obfs-local",<br/>    "plugin_opts": "obfs=tls;obfs-host=usa.baidu.com"<br/>}</pre> | Shadowsocks: [Click for QR Code](https://user-images.githubusercontent.com/12861134/50223864-4b701780-03d7-11e9-92a0-7d86888d1db7.jpg) <br/>`ss://Y2hhY2hhMjAtaWV0Zi1wb2x5MTMwNTpnb29nbGVob3N0cw@ss-3.googlehosts.org:2333?plugin=obfs-local%3Bobfs%3Dtls%3Bobfs-host%3Dusa.baidu.com#GH%20SERVER%203%20TLS` <br/> |
| SS-4 | <pre>{<br/>    "server":"ss-4.googlehosts.org",<br/>    "server_port":2333,<br/>    "password":"googlehosts",<br/>    "method":"chacha20-ietf-poly1305",<br/>    "plugin": "obfs-local",<br/>    "plugin_opts": "obfs=tls;obfs-host=usa.baidu.com"<br/>}</pre> | Shadowsocks: [Click for QR Code](https://user-images.githubusercontent.com/12861134/50221687-f204ea00-03d0-11e9-87e0-90791a883627.jpg) <br/>`ss://Y2hhY2hhMjAtaWV0Zi1wb2x5MTMwNTpnb29nbGVob3N0cw@ss-4.googlehosts.org:2333?plugin=obfs-local%3Bobfs%3Dtls%3Bobfs-host%3Dusa.baidu.com#GH%20SERVER%204%20TLS` <br/> |

#### HTTP Obfuscation
| Servers | JSON Data | Shadowsocks Links |
|  :-:  |    ---   |       :-:        |
| SS-1 | <pre>{<br/>    "server":"ss-1.googlehosts.org",<br/>    "server_port":2334,<br/>    "password":"googlehosts",<br/>    "method":"chacha20-ietf-poly1305",<br/>    "plugin": "obfs-local",<br/>    "plugin_opts": "obfs=http;obfs-host=usa.baidu.com"<br/>}</pre> | Shadowsocks: [Click for QR Code](https://user-images.githubusercontent.com/12861134/41191763-a833c28a-6c26-11e8-95de-16d9bcea6d8d.png) <br/>`ss://Y2hhY2hhMjAtaWV0Zi1wb2x5MTMwNTpnb29nbGVob3N0cw@ss-1.googlehosts.org:2334?plugin=obfs-local%3Bobfs%3Dhttp%3Bobfs-host%3Dusa.baidu.com#GH%20SERVER%201%20HTTP` <br/> |
| SS-2 | <pre>{<br/>    "server":"ss-2.googlehosts.org",<br/>    "server_port":2334,<br/>    "password":"googlehosts",<br/>    "method":"chacha20-ietf-poly1305",<br/>    "plugin": "obfs-local",<br/>    "plugin_opts": "obfs=http;obfs-host=usa.baidu.com"<br/>}</pre> | Shadowsocks: [Click for QR Code](https://user-images.githubusercontent.com/12861134/41191954-8c8965c8-6c29-11e8-884d-cd31ad49fe58.png) <br/>`ss://Y2hhY2hhMjAtaWV0Zi1wb2x5MTMwNTpnb29nbGVob3N0cw@ss-2.googlehosts.org:2334?plugin=obfs-local%3Bobfs%3Dhttp%3Bobfs-host%3Dusa.baidu.com#GH%20SERVER%202%20HTTP` <br/> |
| SS-3 | <pre>{<br/>    "server":"ss-3.googlehosts.org",<br/>    "server_port":2334,<br/>    "password":"googlehosts",<br/>    "method":"chacha20-ietf-poly1305",<br/>    "plugin": "obfs-local",<br/>    "plugin_opts": "obfs=http;obfs-host=usa.baidu.com"<br/>}</pre> | Shadowsocks: [Click for QR Code](https://user-images.githubusercontent.com/12861134/50223864-4b701780-03d7-11e9-92a0-7d86888d1db7.jpg) <br/>`ss://Y2hhY2hhMjAtaWV0Zi1wb2x5MTMwNTpnb29nbGVob3N0cw@ss-3.googlehosts.org:2334?plugin=obfs-local%3Bobfs%3Dhttp%3Bobfs-host%3Dusa.baidu.com#GH%20SERVER%203%20HTTP` <br/> |
| SS-4 | <pre>{<br/>    "server":"ss-4.googlehosts.org",<br/>    "server_port":2334,<br/>    "password":"googlehosts",<br/>    "method":"chacha20-ietf-poly1305",<br/>    "plugin": "obfs-local",<br/>    "plugin_opts": "obfs=http;obfs-host=usa.baidu.com"<br/>}</pre> | Shadowsocks: [Click for QR Code](https://user-images.githubusercontent.com/12861134/50221687-f204ea00-03d0-11e9-87e0-90791a883627.jpg) <br/>`ss://Y2hhY2hhMjAtaWV0Zi1wb2x5MTMwNTpnb29nbGVob3N0cw@ss-4.googlehosts.org:2334?plugin=obfs-local%3Bobfs%3Dhttp%3Bobfs-host%3Dusa.baidu.com#GH%20SERVER%204%20HTTP` <br/> |


## SOCKS5 and MTProto Proxies for Telegram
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

### Server List
| Servers | SOCKS5 | MTProto |
|   :-:   |   :--  |   :--   |
|  TG-1 | [![](https://img.shields.io/badge/Add-TG--1_Socks5-brightgreen.svg)][socks5-1]<br/>Address: `tg-1.googlehosts.org`<br/>Port: `2334`<br/>Username: `googlehosts`<br/>Password: `socks5` | [![](https://img.shields.io/badge/Add-TG--1_MTProto-brightgreen.svg)][mtp-1]<br/>Address:  `tg-1.googlehosts.org`<br/>Port: `2335`<br/>Secret: `11420F158FF9E8453BD7D082E2CDCEEA` |
|  TG-2 | [![](https://img.shields.io/badge/Add-TG--2_Socks5-brightgreen.svg)][socks5-2]<br/>Address: `tg-2.googlehosts.org`<br/>Port: `2334`<br/>Username: `googlehosts`<br/>Password: `socks5` | [![](https://img.shields.io/badge/Add-TG--2_MTProto-brightgreen.svg)][mtp-2]<br/>Address:  `tg-2.googlehosts.org`<br/>Port: `2335`<br/>Secret: `11420F158FF9E8453BD7D082E2CDCEEA` |
|  TG-3 | [![](https://img.shields.io/badge/Add-TG--3_Socks5-brightgreen.svg)][socks5-3]<br/>Address: `tg-3.googlehosts.org`<br/>Port: `2334`<br/>Username: `googlehosts`<br/>Password: `socks5` | [![](https://img.shields.io/badge/Add-TG--3_MTProto-brightgreen.svg)][mtp-3]<br/>Address:  `tg-3.googlehosts.org`<br/>Port: `2335`<br/>Secret: `11420F158FF9E8453BD7D082E2CDCEEA` |
|  TG-4 | [![](https://img.shields.io/badge/Add-TG--4_Socks5-brightgreen.svg)][socks5-4]<br/>Address: `tg-4.googlehosts.org`<br/>Port: `2334`<br/>Username: `googlehosts`<br/>Password: `socks5` | [![](https://img.shields.io/badge/Add-TG--4_MTProto-brightgreen.svg)][mtp-4]<br/>Address:  `tg-4.googlehosts.org`<br/>Port: `2335`<br/>Secret: `11420F158FF9E8453BD7D082E2CDCEEA` |
|  TG-5 | [![](https://img.shields.io/badge/Add-TG--5_Socks5-brightgreen.svg)][socks5-5]<br/>Address: `tg-5.googlehosts.org`<br/>Port: `2334`<br/>Username: `googlehosts`<br/>Password: `socks5` | [![](https://img.shields.io/badge/Add-TG--5_MTProto-brightgreen.svg)][mtp-5]<br/>Address:  `tg-5.googlehosts.org`<br/>Port: `2335`<br/>Secret: `11420F158FF9E8453BD7D082E2CDCEEA` |
|  TG-6<br/>**Optimized for Chinese users** | [![](https://img.shields.io/badge/Add-TG--6_Socks5-brightgreen.svg)][socks5-6]<br/>Address: `tg-6.googlehosts.org`<br/>Port: `2334`<br/>Username: `googlehosts`<br/>Password: `socks5` | [![](https://img.shields.io/badge/Add-TG--6_MTProto-brightgreen.svg)][mtp-6]<br/>Address:  `tg-6.googlehosts.org`<br/>Port: `2335`<br/>Secret: `11420F158FF9E8453BD7D082E2CDCEEA` |
|  TG-7<br/>**Optimized for Chinese users** | [![](https://img.shields.io/badge/Add-TG--7_Socks5-brightgreen.svg)][socks5-7]<br/>Address: `tg-7.googlehosts.org`<br/>Port: `2334`<br/>Username: `googlehosts`<br/>Password: `socks5` | [![](https://img.shields.io/badge/Add-TG--7_MTProto-brightgreen.svg)][mtp-7]<br/>Address:  `tg-7.googlehosts.org`<br/>Port: `2335`<br/>Secret: `11420F158FF9E8453BD7D082E2CDCEEA` |
|  TG-8<br/>**Optimized for Iran users** | [![](https://img.shields.io/badge/Add-TG--8_Socks5-brightgreen.svg)][socks5-8]<br/>Address: `tg-8.googlehosts.org`<br/>Port: `2334`<br/>Username: `googlehosts`<br/>Password: `socks5` | [![](https://img.shields.io/badge/Add-TG--8_MTProto-brightgreen.svg)][mtp-8]<br/>Address:  `tg-8.googlehosts.org`<br/>Port: `2335`<br/>Secret: `11420F158FF9E8453BD7D082E2CDCEEA` |
|  TG-9<br/>**Optimized for Iran users** | [![](https://img.shields.io/badge/Add-TG--9_Socks5-brightgreen.svg)][socks5-9]<br/>Address: `tg-9.googlehosts.org`<br/>Port: `2334`<br/>Username: `googlehosts`<br/>Password: `socks5` | [![](https://img.shields.io/badge/Add-TG--9_MTProto-brightgreen.svg)][mtp-9]<br/>Address:  `tg-9.googlehosts.org`<br/>Port: `2335`<br/>Secret: `11420F158FF9E8453BD7D082E2CDCEEA` |
