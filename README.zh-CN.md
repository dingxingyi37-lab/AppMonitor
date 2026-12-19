# AppMonitor 1.6.0

[English](README.md)

AppMonitor 是一款面向 Android 开发者和测试人员的本机诊断工具。选择你拥有或获准测试的应用后，可以查看系统可见的日志摘要，在复现问题时手动打点，再导出 TXT 或 JSON 报告。要分析连接，可以单独开启本机 VPN 抓包，并用 Wireshark 打开仅含包头的 PCAP 文件。

## 记录范围

- **应用日志**按所选应用的 UID 筛选。报告保留时间、级别、标签、进程和线程编号、消息分类及手动标记，省略原始消息正文。系统可能限制可见日志。AppMonitor 不会自动采集传感器数据。
- **网络抓包**需要用户确认，只处理所选应用经本机 VPN 转发的流量。PCAP 保留 IP 基础包头及可识别的 TCP 或 UDP 固定包头，不写入应用层正文。AppMonitor 不解密 HTTPS。IP 地址、端口和时间仍可能暴露隐私。抓包与日志监控分开运行，抓包可能影响现有 VPN 连接。
- **蓝牙 HCI 导出**需要单独操作。它从系统错误报告中提取设备级记录，不按所选应用过滤，可能包含多台蓝牙设备的标识和完整通信内容。请勿公开原始日志、报告、抓包文件或配对信息。

## 开始使用

支持 Android 10 及以上的 arm64-v8a 设备。界面提供 16 种语言。日志监控需要通过 USB、无线调试或已有的 Shizuku 服务授权。首次无线配对需要 Android 11 及以上版本和可信 Wi-Fi。内置助手单次最长运行 8 小时，可随时关闭。网络抓包使用 Android 的 VPN 授权。

选择目标应用，开始监听，复现问题时用通知栏打点。停止后，在「报告」中选择会话和导出格式。网络抓包和蓝牙导出各有独立入口。

## 在 Windows 上构建

1. 准备 PowerShell 7、JDK 25、Python 3.10 或更高版本、Go 1.27.5、Android SDK Platform 35 及 Build-Tools 35.0.0。
2. 设置 JAVA_HOME 和 ANDROID_HOME，确认 python 和 go 在 PATH 中。
3. 在含 AndroidManifest.xml 的目录运行以下命令。

```powershell
./build.ps1
```

首次构建需要联网。脚本按 dependencies.lock.json 下载并校验依赖，通过 go.sum 校验 Go 模块，在项目根目录生成 AppMonitor.apk。签名密钥和密码由本机生成，存放在 work 目录。请妥善保管，勿提交到仓库。不同签名的安装包无法直接覆盖安装。

第三方声明见 [依赖声明](assets/THIRD_PARTY_NOTICES.txt)、[无线调试依赖声明](assets/WIRELESS_NOTICES.txt)和 [Shizuku 许可](lib/LICENSE.txt)。无线调试声明中的 lib/source 指完整开发归档。精简源码包不包含该目录，SPAKE2 上游源码见声明中的项目链接。
