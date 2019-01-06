- 本教程仅可用于Google相关域名,并仅限Chrome使用

- 由于Apple的限制，**以上域名在iOS平台一律无法使用**，本教程亦不适用于iOS平台。
- 请确保您的网络环境具有完整的UDP支持，并且您已关闭所有全局代理设置（特别是HTTP/HTTPS代理服务器）。**如果您必须设置全局HTTP/HTTPS代理才能上网（家庭宽带和移动网络一般无此情况；此处主要是指部分校园或单位的网络环境），则本教程不适用于此网络环境。**
- **请确保您已更新hosts至最新版。**
- 请确保您的Google Chrome为官方原装完整版，版本为55或更高，并已经访问过 `chrome://flags/#enable-quic` 将Experimental QUIC protocol设置为Enabled。**Chromium以及任何基于Chromium开发的其他浏览器，由于默认配置以及可能的功能删减问题，我们不提供任何支持（即便它们理论上也可访问）。为保证测试效果，请使用官方渠道下载安装的Google Chrome进行测试。**[点此下载最新版Google Chrome](https://www.google.cn/chrome/)

## TL;DR
```
google-chrome --quic-host-whitelist="https://103.124.106.174" --origin-to-force-quic-on=103.124.106.174:443
```

## Windows
1. 找到Google Chrome的快捷方式。如果没有，请找到Google Chrome的安装目录，右键chrome.exe并新建一个。
2. 右键单击快捷方式，选择“属性”→“快捷方式”选项卡。  

3. 找到“目标”文本框，在原有内容的**后面**粘贴如下内容（注意**不是替换**以及**开头的空格**）：  
```
 --quic-host-whitelist="https://103.124.106.174" --origin-to-force-quic-on=103.124.106.174:443
```  
例如，原先的内容是  
```
"C:\Program Files (x86)\Google\Chrome\Application\chrome.exe"
```  
则修改后的内容应为  
```
"C:\Program Files (x86)\Google\Chrome\Application\chrome.exe" --quic-host-whitelist="https://103.124.106.174" --origin-to-force-quic-on=103.124.106.174:443
```
4. 单击“确定”保存设置。  
5. 如果此时仍有打开的Google Chrome窗口或任何Google Chrome进程（包括后台进程），**请全部关闭（必要时请重启系统）**，然后使用此快捷方式启动Google Chrome。

## Android
1. 访问 `chrome://flags/#enable-command-line-on-non-rooted-devices` 并将高亮选项（Enable command line on non-rooted devices）设置为Enabled。
2. 如果您的设备： 
- 已ROOT：
  1. 使用支持ROOT权限访问的文件浏览器在 `/data/local/tmp/` 目录下创建一个名为 `chrome-command-line` 的文件。
  2. 粘贴如下内容并保存文件：  
```