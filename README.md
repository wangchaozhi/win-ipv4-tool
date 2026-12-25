<div align="center">

<img src="docs/logo.svg" width="96" height="96" alt="win-ipv4-tool Logo" />

# win-ipv4-tool

<p align="center">
  <img src="docs/cover.png" alt="win-ipv4-tool cover" width="800" />
</p>

**轻量级 Windows 桌面工具，快速切换网卡 IPv4 地址、网关与 DNS 配置**

[![Release](https://img.shields.io/github/v/release/wangchaozhi/win-ipv4-tool?color=007aff&label=Release)](https://github.com/wangchaozhi/win-ipv4-tool/releases)
[![Stars](https://img.shields.io/github/stars/wangchaozhi/win-ipv4-tool?style=flat&color=f59e0b)](https://github.com/wangchaozhi/win-ipv4-tool/stargazers)

**简体中文** | [English](README.en.md) | [日本語](README.ja.md)

[下载最新版](https://github.com/wangchaozhi/win-ipv4-tool/releases/latest)

</div>

基于 WPF（C# / .NET 8）开发的轻量级 Windows 网卡 IPv4 配置工具，无需层层打开控制面板，即可快速切换物理网卡的 IPv4 地址、子网掩码、默认网关与 DNS 服务器。

## 功能特性

- **物理网卡识别**：自动列出非虚拟的以太网和 Wi-Fi 网卡，并显示名称、描述与当前连接状态。
- **DHCP 与静态 IPv4 切换**：支持一键切换自动获取 IP（DHCP）或手动设置 IP 地址、子网掩码和默认网关。
- **自动与自定义 DNS**：支持自动获取 DNS，或自定义首选 / 备用 DNS 服务器（默认预填 `114.114.114.114` 与 `8.8.8.8`）。
- **输入格式校验**：应用前通过正则表达式校验 IPv4 地址、子网掩码、网关及 DNS 地址格式。
- **异步 `netsh` 应用**：后台异步调用 Windows `netsh interface ip` 命令写入网络配置，并弹窗反馈执行结果或错误信息。

## 使用方法

1. 从 [Releases](https://github.com/wangchaozhi/win-ipv4-tool/releases/latest) 下载最新版本，或自行从源码构建。
2. 以**管理员权限**运行程序（已通过 `app.manifest` 自动请求 UAC 提权，以满足 `netsh` 修改网卡配置所需权限）。
3. 在下拉列表中选择需要修改的网卡。
4. 勾选「自动获取IP地址」，或取消勾选后填写静态 IP 地址、子网掩码与默认网关。
5. 勾选「自动获取DNS服务器地址」，或取消勾选后填写首选及可选的备用 DNS 服务器。
6. 点击「应用设置」完成配置。

## 从源码构建

### 环境要求

- Windows 10 / 11
- [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)（`net8.0-windows`）

### 构建命令

```bash
dotnet build WpfApp10/WpfApp10.sln -c Release
```

构建产物 `Ipv4Tool.exe` 位于 `WpfApp10/bin/Release/net8.0-windows/` 目录下。
