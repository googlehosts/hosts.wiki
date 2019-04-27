# This page is currently unmaintained
**Some information might be outdated. Feel free to open an issue if you have any questions.**


***


Thanks for contributing to this project!  
**NOTE: This FAQ is mostly aimed at users in mainland China; some cases described below may not apply to other countries/regions.**

### Why are we still unable to use Google/Twitter/Facebook/OneDrive/Dropbox?
GFW has made use of a vulnerability in current protocol to identify and block these websites when you attempt to visit them. To fully fix this problem, you'll have to wait for the official release of the new protocol (a.k.a TLS 1.3).  
This might take a moment, plus both your browsers/clients and their servers are required to upgrade in order to make it work.  
~~By the develop schedule, upgraded browsers are expected to release in Januray 2018. [The latest version of TLS 1.3 (draft 23) was released on January 5, 2018](https://tools.ietf.org/html/draft-ietf-tls-tls13-23). It will be accepted on February 25 unless further changes occurs.~~ [Draft 24 was released on February 15, 2018](https://tools.ietf.org/html/draft-ietf-tls-tls13-24). No further information at the moment.  
Please consider using other method to use these services.  
_To Iran users: We can confirm that the Iran government is also using this method to block sites (Tested with Facebook). Unfortunately this means you'll also have to wait._

### Why can't we use Telegram via HOSTS?
Except the [WEB version](https://web.telegram.org), all Telegram clients are using IP to connect to Telegram servers directly. Since this process does not involve domain resolving, HOSTS will not work with Telegram clients.<br>
This is also one of the reason why we provide [public SOCKS5 proxies](https://github.com/googlehosts/hosts/wiki/Telegram-%E5%9F%BA%E6%9C%AC%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97).<br>
Meanwhile, due to the continuous attack caused by [the Great Cannon](https://en.wikipedia.org/wiki/Great_Cannon), Telegram servers also denies access of most IPs from mainland China, that means you are likely unable to sign in even with domains of the WEB version in HOSTS file.

### Why do some of the sites loading slowly - blank at the beginning and shows a bunch of mess after loading?

It is likely that these sites are using public resources provided by Google. Due to [the reasons explained above](#why-are-we-still-unable-to-use-googletwitterfacebookonedrivedropbox), these sites will usually stuck at loading resources from Google until timed out. [StackOverflow](https://stackoverflow.com/) is a great example of such websites.<br>
Please note that under most cases, when this problem occurs it **does NOT mean the website is getting blocked**; Even if we add them into HOSTS, things are probably not going to get better.

### How to use HOSTS anyway?

You'll have to use your favorite text editor to open a specific file **with administrator permission**:<br>
**Windows users:** `%WINDIR%\system32\drivers\etc\hosts`<br>
**Linux/MacOS/Android users:** `/etc/hosts`<br>
Replace all the content with [this](https://raw.githubusercontent.com/googlehosts/hosts/master/hosts-files/hosts).

For Android users, this means you'll have to get your device ROOTed. If you don't prefer this way, consider using [Daedalus](https://github.com/iTXTech/Daedalus) to do the trick.
