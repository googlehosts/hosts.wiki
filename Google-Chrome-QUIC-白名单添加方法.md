- 本教程仅适用于以下 Google 相关域名：
```
www.google.com
ipv4.google.com
ipv6.google.com
*.youtube.com
```
访问其他 Google 相关域名无需按本教程设置。
- 由于 Apple 的限制，以上域名在 iOS 平台一律无法使用，本教程亦不适用于 iOS 平台。
- 请确保您的 Google Chrome 版本为 55 或更高。
- 下面以同时使用 `ipv4.google.com` 和 `ipv6.google.com` 两个域名的情况为例，如您需要使用更多域名，请照此进行调整。

## TL;DR
`google-chrome --quic-host-whitelist="https://ipv4.google.com" --quic-host-whitelist="https://ipv6.google.com" "https://ipv4.google.com"`

## Android
1. 访问 `chrome://flags/#enable-command-line-on-non-rooted-devices` 并将高亮选项（command line on non-rooted devices）设置为 Enabled。
2. 如果您的设备：
  - 已 ROOT：使用支持 ROOT 权限访问的文件浏览器在 `/data/local/tmp/` 目录下创建一个名为 `chrome-command-line` 的文件。
  - 未 ROOT：进入系统设置中的开发者选项，并启用 USB 调试，将设备连接至电脑，安装好 adb 后执行如下命令：  
  `adb shell vi  /data/local/tmp/chrome-command-line`  
  然后按一下 I 键。
3. 粘贴如下内容：  
`google-chrome --quic-host-whitelist="https://ipv4.google.com" --quic-host-whitelist="https://ipv6.google.com" "https://ipv4.google.com"`  
未 ROOT 的用户，请轻按一下鼠标右键即可粘贴。
4. 保存文件。未 ROOT 的用户，请先按 Esc 键，然后输入 `:wq` 并回车。
5. 强制终止 Google Chrome 应用，然后再次启动它。
6. 访问 `chrome://version` 并检查 Command Line 一行是否含有上述粘贴的内容。如果操作正确但仍未显示，请尝试再次强制终止并启动。