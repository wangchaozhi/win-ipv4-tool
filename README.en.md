<div align="center">

<img src="docs/logo.svg" width="96" height="96" alt="win-ipv4-tool Logo" />

# win-ipv4-tool

<p align="center">
  <img src="docs/cover.png" alt="win-ipv4-tool cover" width="800" />
</p>

**Lightweight Windows desktop utility for quickly configuring network adapter IPv4 & DNS settings**

[![Release](https://img.shields.io/github/v/release/wangchaozhi/win-ipv4-tool?color=007aff&label=Release)](https://github.com/wangchaozhi/win-ipv4-tool/releases)
[![Stars](https://img.shields.io/github/stars/wangchaozhi/win-ipv4-tool?style=flat&color=f59e0b)](https://github.com/wangchaozhi/win-ipv4-tool/stargazers)

[简体中文](README.md) | **English** | [日本語](README.ja.md)

[Download Latest](https://github.com/wangchaozhi/win-ipv4-tool/releases/latest)

</div>

A lightweight Windows WPF (C# / .NET 8) utility that lets you quickly inspect physical network adapters and switch IPv4 addresses, subnet masks, default gateways, and DNS servers without digging through nested Windows Control Panel dialogs.

## Features

- **Physical adapter discovery**: Automatically lists non-virtual Ethernet and Wi-Fi network adapters with their name, description, and operational status.
- **DHCP & Static IPv4**: Toggle between automatic IP assignment (DHCP) and manual static configuration (IP address, subnet mask, and default gateway).
- **Automatic & Custom DNS**: Toggle between automatic DNS and custom Preferred / Alternate DNS servers (prefilled with `114.114.114.114` and `8.8.8.8`).
- **Input validation**: Validates IPv4 addresses, subnet masks, gateways, and DNS server addresses with regex before applying changes.
- **Async `netsh` execution**: Applies configuration asynchronously via Windows `netsh interface ip` commands and reports command results or errors in a dialog.

## Usage

1. Download the latest executable from [Releases](https://github.com/wangchaozhi/win-ipv4-tool/releases/latest) or build from source.
2. Run the app with **Administrator** privileges (requested automatically via `app.manifest` so `netsh` can update adapter settings).
3. Select a network adapter from the dropdown list.
4. Choose **Auto IP (DHCP)** or uncheck it to enter a static IP address, subnet mask, and default gateway.
5. Choose **Auto DNS** or uncheck it to enter Preferred and optional Alternate DNS servers.
6. Click **Apply Settings** (`应用设置`) to apply the configuration.

## Build from Source

### Requirements

- Windows 10 / 11
- [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0) (`net8.0-windows`)

### Commands

```bash
dotnet build WpfApp10/WpfApp10.sln -c Release
```

The compiled executable (`Ipv4Tool.exe`) will be placed under `WpfApp10/bin/Release/net8.0-windows/`.
