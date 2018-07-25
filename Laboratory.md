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
- This configuration enables the `simple-obfs` plugin by default, make sure it is installed on your system ([Windows](https://github.com/shadowsocks/simple-obfs/releases)/[Android](https://play.google.com/store/apps/details?id=com.github.shadowsocks.plugin.obfs_local)); otherwise please disable it (not recommended).  