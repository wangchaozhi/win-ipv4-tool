<div align="center">

<img src="docs/logo.svg" width="96" height="96" alt="win-ipv4-tool Logo" />

# win-ipv4-tool

<p align="center">
  <img src="docs/cover.png" alt="win-ipv4-tool cover" width="800" />
</p>

**Windows ネットワークアダプターの IPv4・DNS 設定を素早く切り替える軽量デスクトップツール**

[![Release](https://img.shields.io/github/v/release/wangchaozhi/win-ipv4-tool?color=007aff&label=Release)](https://github.com/wangchaozhi/win-ipv4-tool/releases)
[![Stars](https://img.shields.io/github/stars/wangchaozhi/win-ipv4-tool?style=flat&color=f59e0b)](https://github.com/wangchaozhi/win-ipv4-tool/stargazers)

[简体中文](README.md) | [English](README.en.md) | **日本語**

[最新版をダウンロード](https://github.com/wangchaozhi/win-ipv4-tool/releases/latest)

</div>

Windows 向けの軽量な WPF（C# / .NET 8）ユーティリティです。コントロールパネルの深い階層を開かずに、物理ネットワークアダプターの IPv4 アドレス・サブネットマスク・デフォルトゲートウェイ・DNS サーバー設定を素早く切り替えられます。

## 主な機能

- **物理アダプターの自動検出**：仮想アダプターを除外し、Ethernet および Wi-Fi アダプターを名前・説明・接続状態付きで一覧表示します。
- **DHCP / 固定 IPv4 の切り替え**：IP アドレスの自動取得（DHCP）と、手動の IP アドレス・サブネットマスク・デフォルトゲートウェイ設定を切り替えられます。
- **自動 / カスタム DNS**：DNS の自動取得と、優先 / 代替 DNS サーバーの手動設定（初期値：`114.114.114.114` / `8.8.8.8`）に対応しています。
- **入力バリデーション**：設定適用前に IPv4 アドレス・サブネットマスク・ゲートウェイ・DNS 形式を正規表現で検証します。
- **非同期 `netsh` 実行**：Windows の `netsh interface ip` コマンドを非同期で実行し、結果やエラーをダイアログで通知します。

## 使い方

1. [Releases](https://github.com/wangchaozhi/win-ipv4-tool/releases/latest) から最新版をダウンロードするか、ソースからビルドします。
2. **管理者権限**でアプリを起動します（`netsh` 実行のため `app.manifest` により自動的に昇格を要求します）。
3. ドロップダウンから対象のネットワークアダプターを選択します。
4. 「自動取得（DHCP）」を選ぶか、チェックを外して固定 IP・サブネットマスク・デフォルトゲートウェイを入力します。
5. DNS を自動取得するか、チェックを外して優先・代替 DNS サーバーを入力します。
6. 「应用设置」（設定を適用）をクリックして反映します。

## ソースからのビルド

### 動作要件

- Windows 10 / 11
- [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)（`net8.0-windows`）

### ビルド手順

```bash
dotnet build WpfApp10/WpfApp10.sln -c Release
```

ビルドされた実行ファイル（`Ipv4Tool.exe`）は `WpfApp10/bin/Release/net8.0-windows/` に出力されます。
