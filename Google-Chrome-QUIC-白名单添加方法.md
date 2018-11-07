- 本教程仅适用于以下 Google 相关域名：
```
www.google.com
ipv4.google.com
ipv6.google.com
*.youtube.com
```
访问其他 Google 相关域名无需按本教程设置。
- 由于 Apple 的限制，以上域名在 iOS 平台一律无法使用，本教程亦不适用于 iOS 平台。
- 请确保您的 Google Chrome 版本为 55 或更高，并已经访问过 `chrome://flags/#enable-quic` 将 Experimental QUIC protocol 设置为 Enabled。[点此下载最新版 Google Chrome](https://www.google.cn/chrome/)
- 下面以同时使用 `ipv4.google.com` 和 `ipv6.google.com` 两个域名的情况为例，如您需要使用更多域名，请照此进行调整。

## TL;DR
```
google-chrome --quic-host-whitelist="https://ipv4.google.com" --quic-host-whitelist="https://ipv6.google.com" "https://ipv4.google.com"
```

如果您想将所有适用的域名添加至 QUIC 白名单（最终更新于2018年11月7日）：  
```
google-chrome --quic-host-whitelist="https://www.google.com.hk" "https://www.google.com.hk"
```

## Windows
1. 找到 Google Chrome 的快捷方式。如果没有，请找到 Google Chrome 的安装目录，右键 chrome.exe 并新建一个。
2. 右键单击快捷方式，选择“属性”→“快捷方式”选项卡。
  
![](https://user-images.githubusercontent.com/15853348/48111006-55581400-e28a-11e8-8e0f-4e4283f0cd4b.png)

3. 找到“目标”文本框，在原有内容的**后面**粘贴如下内容（注意**不是替换**以及**开头的空格**）：  
```
 --quic-host-whitelist="https://ipv4.google.com" --quic-host-whitelist="https://ipv6.google.com" "https://ipv4.google.com"
```  
_例如，原先的内容是 `"C:\Program Files (x86)\Google\Chrome\Application\chrome.exe"`，则修改后的内容应为 `"C:\Program Files (x86)\Google\Chrome\Application\chrome.exe" --quic-host-whitelist="https://ipv4.google.com" --quic-host-whitelist="https://ipv6.google.com" "https://ipv4.google.com"`。_  

![](https://user-images.githubusercontent.com/15853348/48111101-d1eaf280-e28a-11e8-8665-1b878f96d5b9.png)

4. 单击“确定”保存设置，然后使用此快捷方式启动 Google Chrome。

## Android
1. 访问 `chrome://flags/#enable-command-line-on-non-rooted-devices` 并将高亮选项（Enable command line on non-rooted devices）设置为 Enabled。
2. 如果您的设备：
   - 已 ROOT：使用支持 ROOT 权限访问的文件浏览器在 `/data/local/tmp/` 目录下创建一个名为 `chrome-command-line` 的文件。
   - 未 ROOT：进入系统设置中的开发者选项，并启用 USB 调试，将设备连接至电脑，安装好 adb 后执行如下命令：  
     `adb shell vi  /data/local/tmp/chrome-command-line`  
     然后按一下 I 键。
3. 粘贴如下内容：  
```
google-chrome --quic-host-whitelist="https://ipv4.google.com" --quic-host-whitelist="https://ipv6.google.com" "https://ipv4.google.com"
```  
未 ROOT 的用户，请轻按一下鼠标右键即可粘贴。
4. 保存文件。未 ROOT 的用户，请先按 Esc 键，然后输入 `:wq` 并回车。
5. 强制终止 Google Chrome 应用，然后再次启动它。
6. 访问 `chrome://version` 并检查 Command Line 一行是否含有上述粘贴的内容。如果操作正确但仍未显示，请尝试再次强制终止并启动。
7. 如果确认 Command Line 一行含有上述粘贴的内容，但仍然无法连接，请新建一个选项卡并访问适用域名中的任何一个，然后不要切换或关闭选项卡，直接强制终止并启动。