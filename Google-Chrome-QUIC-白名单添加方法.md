- 截止到2018年11月7日，本教程仅适用于以下 Google 相关域名：
<!-- ```
www.google.com
ipv4.google.com
ipv6.google.com
*.youtube.com
``` -->
```
www.google.com.hk
```
<!-- 访问其他 Google 相关域名无需按本教程设置。 -->
- 由于 Apple 的限制，以上域名在 iOS 平台一律无法使用，本教程亦不适用于 iOS 平台。
- 请确保您已更新 hosts 至最新版。
- 请确保您的 Google Chrome 为官方原装完整版，版本为 55 或更高，并已经访问过 `chrome://flags/#enable-quic` 将 Experimental QUIC protocol 设置为 Enabled。**Chromium 以及任何基于 Chromium 开发的其他浏览器，由于默认配置以及可能的功能删减问题，我们不提供任何支持（即便它们理论上也可访问）。为保证测试效果，请使用官方渠道下载安装的 Google Chrome 进行测试。**[点此下载最新版 Google Chrome](https://www.google.cn/chrome/)
- 如您不需要使用所有域名，请自行删减命令行参数。

## TL;DR
```
google-chrome --quic-host-whitelist="https://www.google.com.hk" --origin-to-force-quic-on=www.google.com.hk:443 "https://www.google.com.hk"
```

## Windows
1. 找到 Google Chrome 的快捷方式。如果没有，请找到 Google Chrome 的安装目录，右键 chrome.exe 并新建一个。
2. 右键单击快捷方式，选择“属性”→“快捷方式”选项卡。  
![](https://user-images.githubusercontent.com/15853348/48111006-55581400-e28a-11e8-8e0f-4e4283f0cd4b.png)
3. 找到“目标”文本框，在原有内容的**后面**粘贴如下内容（注意**不是替换**以及**开头的空格**）：  
```
 --quic-host-whitelist="https://www.google.com.hk" --origin-to-force-quic-on=www.google.com.hk:443 "https://www.google.com.hk"
```  
例如，原先的内容是  
```
"C:\Program Files (x86)\Google\Chrome\Application\chrome.exe"
```  
则修改后的内容应为  
```
"C:\Program Files (x86)\Google\Chrome\Application\chrome.exe" --quic-host-whitelist="https://www.google.com.hk" --origin-to-force-quic-on=www.google.com.hk:443 "https://www.google.com.hk"
```
![](https://user-images.githubusercontent.com/15853348/48111101-d1eaf280-e28a-11e8-8665-1b878f96d5b9.png)
4. 单击“确定”保存设置。  
5. 如果此时仍有打开的 Google Chrome 窗口或任何 Google Chrome 进程（包括后台进程），**请全部关闭（必要时请重启系统）**，然后使用此快捷方式启动 Google Chrome。

## Android
1. 访问 `chrome://flags/#enable-command-line-on-non-rooted-devices` 并将高亮选项（Enable command line on non-rooted devices）设置为 Enabled。
2. 如果您的设备： 
- 已 ROOT：
  1. 使用支持 ROOT 权限访问的文件浏览器在 `/data/local/tmp/` 目录下创建一个名为 `chrome-command-line` 的文件。
  2. 粘贴如下内容并保存文件：  
```
google-chrome --quic-host-whitelist="https://www.google.com.hk" --origin-to-force-quic-on=www.google.com.hk:443 "https://www.google.com.hk"
```  
- 未 ROOT，但是有带终端的第三方 recovery（例如 TWRP）：  
  重启设备进入 recovery 并打开终端，确保 /data 分区已正确挂载，然后执行如下命令并重启：
```
echo 'google-chrome --quic-host-whitelist=\"https://www.google.com.hk\" --origin-to-force-quic-on=www.google.com.hk:443 \"https://www.google.com.hk\"' > /data/local/tmp/chrome-command-line
```
- 未 ROOT，也没有带终端的第三方 recovery：
  1. 启用系统设置的“开发者选项”并启用其中的“USB 调试”。
  2. 在电脑上安装好 ADB 和相应的驱动。
  3. 将设备连接至电脑，并在设备上同意授权（如果有），然后打开命令行窗口或终端并执行如下命令：  
```
adb shell "echo 'google-chrome --quic-host-whitelist=\"https://www.google.com.hk\" --origin-to-force-quic-on=www.google.com.hk:443 \"https://www.google.com.hk\"' > /data/local/tmp/chrome-command-line"
```  
3. **强制终止 Google Chrome 应用**，然后再次启动它。

### 问题诊断
1. 提示“您目前处于离线状态”  
   请使用其他页面进行测试，例如[这个页面](https://www.google.com.hk/teapot)（直连成功后可以看见一个茶壶）。成功直连后再测试搜索。
2. 错误代码 ERR_CONNECTION_RESET  
   访问 `chrome://version` 并检查 Command Line 一行是否含有上述命令中出现的命令行参数（您应该可以看到诸如 `--quic-host-whitelist=https://www.google.com.hk` 之类的字样）。只有在正确显示命令行参数之后才可直连。如果您已正确执行上述命令且没有报错，但命令行参数没有显示，请再次尝试强制终止应用并启动。
3. 错误代码 ERR_QUIC_PROTOCOL_ERROR  
   请确保 hosts 已更新至最新版。