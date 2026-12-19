# AppMonitor 1.6.0

[简体中文](README.zh-CN.md)

AppMonitor is an on-device diagnostics tool for Android developers and testers. Select an app you own or have permission to test, review summaries of its system-visible logs, and add timestamped markers as you reproduce an issue. Export the session as TXT or JSON. For connection analysis, start a separate local VPN capture and open the header-only PCAP in Wireshark.

## What gets recorded

- **App logs** are filtered by the selected app’s UID. Reports include timestamps, severity, tags, process and thread IDs, message categories, and manual markers. They omit raw message text. Android may limit log visibility. AppMonitor does not automatically collect sensor data.
- **Network capture** requires confirmation and covers traffic from the selected app that passes through the local VPN. The PCAP contains base IP headers and recognizable fixed TCP or UDP headers. It excludes application payloads. AppMonitor does not decrypt HTTPS. Addresses, ports, and timestamps can still reveal sensitive information. Capture runs separately from logging and may interrupt an existing VPN.
- **Bluetooth HCI export** is a separate action. It extracts device-wide records from an Android bug report. The selected app filter does not apply. The export may include identifiers and complete communications from multiple Bluetooth devices. Keep logs, bug reports, captures, and pairing details private.

## Getting started

AppMonitor supports arm64-v8a devices running Android 10 or later and offers 16 interface languages. Logging requires authorization through USB debugging, wireless debugging, or an existing Shizuku service. Initial wireless pairing requires Android 11 or later and a trusted Wi-Fi network. The built-in helper runs for up to eight hours and can be stopped at any time. Network capture uses Android’s VPN permission.

Select a target app and start logging. Add markers from the notification as you reproduce the issue. Stop logging, select the session in Reports, and choose an export format. Network capture and Bluetooth export have separate controls.

## Building on Windows

1. Install PowerShell 7, JDK 25, Python 3.10 or later, Go 1.27.5, Android SDK Platform 35, and Build-Tools 35.0.0.
2. Set JAVA_HOME and ANDROID_HOME. Ensure python and go are on PATH.
3. Run the following command from the directory containing AndroidManifest.xml.

```powershell
./build.ps1
```

The first build requires internet access. The script downloads and verifies dependencies against dependencies.lock.json, checks Go modules against go.sum, and outputs AppMonitor.apk in the project root. The build generates a local signing key and password under work. Keep them private and out of version control. APKs signed with different keys cannot directly update each other.

See the [third-party notices](assets/THIRD_PARTY_NOTICES.txt), [wireless dependency notices](assets/WIRELESS_NOTICES.txt), and [Shizuku license](lib/LICENSE.txt). The lib/source path in the wireless notices refers to the full development archive. This compact source package omits that directory. The notices link to the upstream SPAKE2 sources.
