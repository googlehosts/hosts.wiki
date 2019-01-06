- 本教程仅可用于Google相关域名,并仅限Chrome使用

- 由于Apple的限制，**以上域名在iOS平台一律无法使用**，本教程亦不适用于iOS平台。
- 请确保您的网络环境具有完整的UDP支持，并且您已关闭所有全局代理设置（特别是HTTP/HTTPS代理服务器）。**如果您必须设置全局HTTP/HTTPS代理才能上网（家庭宽带和移动网络一般无此情况；此处主要是指部分校园或单位的网络环境），则本教程不适用于此网络环境。**
- **请确保您已更新hosts至最新版。**
- 请确保您的Google Chrome为官方原装完整版，版本为55或更高，并已经访问过 `chrome://flags/#enable-quic` 将Experimental QUIC protocol设置为Enabled。**Chromium以及任何基于Chromium开发的其他浏览器，由于默认配置以及可能的功能删减问题，我们不提供任何支持（即便它们理论上也可访问）。为保证测试效果，请使用官方渠道下载安装的Google Chrome进行测试。**[点此下载最新版Google Chrome](https://www.google.cn/chrome/)

## TL;DR
```
google-chrome --quic-host-whitelist="https://103.124.106.174" --origin-to-force-quic-on=103.124.106.174:443
```