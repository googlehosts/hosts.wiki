For English version, click [here](https://github.com/googlehosts/hosts/wiki/FAQ-(English)).  
感谢您参与本项目的维护！

# 常见问题

### 为什么到现在都还上不了 Google/Twitter/Facebook/OneDrive/Dropbox 等服务？
GFW 利用了现有协议中的漏洞对这些网站进行针对性封杀，因此要想修复这个问题必须等待新协议（即 TLS 1.3）的正式发布以及全面部署。  
这可能需要较长的一段时间，且不仅需要您升级至受支持的的浏览器/客户端，还需要这些网站对他们的服务器进行升级；只有同时满足这两个条件，才能恢复这些网站的访问。  
~~按开发时间表，更新后的浏览器将于2018年1月左右推出正式版。[TLS 1.3 的最新草案版本（第 23 号草案）已于2018年1月5日公开](https://tools.ietf.org/html/draft-ietf-tls-tls13-23)。如果没有其他变更，此草案将于2月25日通过。~~[第 24 号草案已于2018年2月15日公开](https://tools.ietf.org/html/draft-ietf-tls-tls13-24)。目前暂时没有进一步的信息。  
在此之前请考虑使用其他方式访问这些网站。

### 为什么无法通过 hosts 登录 Telegram？
除[网页版](https://web.telegram.org)外，Telegram 所有的客户端均使用 IP 直接连接到 Telegram 服务器，此过程不涉及域名解析，故 hosts 对 Telegram 客户端无效。  
这也是我们会提供[公益 SOCKS5 代理](https://github.com/googlehosts/hosts/wiki/Telegram-%E5%9F%BA%E6%9C%AC%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97)的原因之一。  
同时，由于[大炮](https://zh.wikipedia.org/wiki/%E5%A4%A7%E7%82%AE_(%E4%B8%AD%E5%9C%8B%E7%B6%B2%E8%B7%AF%E5%AF%A9%E6%9F%A5))的持续攻击，Telegram 的服务器亦禁止了绝大多数中国大陆 IP 的访问，所以即便 hosts 内有网页版的域名，您也很有可能无法正常登录。

### 为什么有些网站加载缓慢，开始一直是白屏，加载出来后甚至还会排版混乱？

这些网站很有可能引用了 Google 提供的公共资源库。由于[上述原因](#%E4%B8%BA%E4%BB%80%E4%B9%88%E5%88%B0%E7%8E%B0%E5%9C%A8%E9%83%BD%E8%BF%98%E4%B8%8A%E4%B8%8D%E4%BA%86-googletwitterfacebookonedrivedropbox-%E7%AD%89%E6%9C%8D%E5%8A%A1)，这些网站常常会一直会卡在加载 Google 资源这一步，直到浏览器判定连接超时从而放弃加载。[StackOverflow](https://stackoverflow.com/) 就是一个典型的例子。  
请注意，出现这种情况**通常不意味着这些网站被墙了**；即便我们将这些网站添加进 hosts，情况通常也不会有所改善。

# 关于 issue
出于安全考虑，我们建议您通过本项目的[官方 Telegram 群组](https://t.me/googlehosts)提交各类问题报告以及改进建议。  
由于 Telegram 在中国大陆地区同样遭到封锁，如果您没有合适的翻墙工具，[我们提供了公益 SOCKS5 代理帮助您访问 Telegram](https://github.com/googlehosts/hosts/wiki/Telegram-%E5%9F%BA%E6%9C%AC%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97)。

确实要开一个新的 issue？ **在此之前请务必阅读[注意事项](https://github.com/googlehosts/hosts/blob/master/.github/CONTRIBUTING.md)，否则我们有可能会拒绝处理您的 issue，甚至封禁您的账号。**

如果您的 issue 中含有大量 hosts 条目/代码/日志等内容，为方便他人阅读，请使用 ` ``` ` 将这部分内容括起来。  
例如：
````
```
1.1.1.1 adc.com
1.1.1.2 zzz.adc.com
```
````
