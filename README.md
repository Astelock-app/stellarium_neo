# Astelock

Astelockは、NASAのジェット推進研究所（JPL）が提供するHorizonsのデータを利用し、地球接近天体（NEO、地球近傍天体）を中心とした小惑星の位置をStellariumに高精度に表示するアプリケーションです。

地球接近天体の表示精度の向上を目的とした卒業研究の一環として開発しています。

Windows版とmacOS版を無料で公開しています。

**公式サイト：https://astelock-app.github.io/stellarium_neo/**

- [研究背景・目的](https://astelock-app.github.io/stellarium_neo/background/)
- [精度・技術](https://astelock-app.github.io/stellarium_neo/technology/)
- [利用ガイド・トラブルシューティング](https://astelock-app.github.io/stellarium_neo/guide/)

![アポフィスの表示位置の比較](docs/images/apophis_comparison.png)

Stellarium標準の軌道要素とJPL Horizonsから取得した軌道要素を用いたアポフィスの表示位置の比較。

## ダウンロード・インストール

| 対応OS | ダウンロード |
| --- | --- |
| Windows 10 / 11（64bit） | [Windows版（.exe）](https://github.com/Astelock-app/stellarium_neo/releases/download/v0.2.0/Astelock-Setup-v0.2.0.exe) |
| macOS（Intel Mac・Apple Silicon搭載Macで動作確認済み） | [macOS版（.dmg）](https://github.com/Astelock-app/stellarium_neo/releases/download/v0.2.0/Astelock-Setup-v0.2.0-macOS-Intel.dmg) |

[リリース情報](https://github.com/Astelock-app/stellarium_neo/releases/latest)

### 共通の利用環境

- Stellarium本体のインストールが必要です。最新版の使用を推奨します。
- JPL Horizonsなどの利用にはインターネット接続が必要です。
- PythonやFlutterの開発環境は不要です。

### Windows版

1. インストーラ（.exe）をダウンロードします。
2. インストーラを実行し、画面の案内に従ってインストールします。
3. スタートメニューまたはデスクトップのショートカットからAstelockを起動します。

インストールには管理者権限が必要です。

ダウンロード時やインストール時にセキュリティ警告が表示される場合があります。

詳しくは[Windows版のインストール・使用手順](docs/WINDOWS_SETUP.md)をご確認ください。

### macOS版

1. DMGファイルをダウンロードします。
2. DMGファイルを開きます。
3. Astelockを「アプリケーション」フォルダへ移動します。
4. Astelockを起動します。

Intel Mac（macOS Sonoma 14.8.9）およびApple Silicon搭載Macで動作確認を行っています。配布ファイルはIntel Mac向けビルドです。

Appleによる公証を行っていないため、初回起動時にセキュリティ警告が表示される場合があります。

詳しくは[リリース情報](https://github.com/Astelock-app/stellarium_neo/releases/tag/v0.2.0)をご確認ください。

## 研究背景と目的

Stellariumでは、軌道要素をもとに天体の位置を計算しています。地球接近天体では、地球の重力による軌道の変化などの影響で、計算された位置とJPL Horizonsによる位置との差が大きくなる場合があります。

本研究では、以下の3種類の位置を比較し、その差を定量的に評価します。

1. Stellarium標準の軌道要素から計算した位置
2. JPL Horizonsから取得した軌道要素を用いてStellariumで計算した位置
3. JPL Horizonsから取得した赤経・赤緯に基づく位置

これらの比較を通して、地球接近天体の位置をStellariumでより正確に表示する方法を検討します。

## 主な機能

### 地球接近天体の登録・表示

指定した日時の軌道要素をJPL Horizonsから取得し、Stellariumに登録します。Stellariumは登録された軌道要素をもとに天体の位置を計算します。

Stellariumに登録されていない地球接近天体も追加・表示できます。

### 地球接近天体の高精度表示・追尾

指定した観測地点と時間範囲について、JPL Horizonsから赤経（RA）・赤緯（Dec）を取得し、Stellarium上にマーカーで表示します。

Stellariumの時刻に合わせてマーカーの位置を更新することで、天体の動きを確認できます。

赤経・赤緯の取得間隔は最短0.5秒、取得する時間範囲は最大12時間です。ただし、データの取得間隔とStellarium上の表示更新間隔は必ずしも一致しません。

## 天体の検索

以下の形式で天体を検索できます。

| 入力形式 | 入力例 |
| --- | --- |
| 天体名 | Apophis |
| 小惑星番号 | 99942 |
| 仮符号 | 2004 MN4 |
| SPK-ID | 2099942 |
| 日本語名 | アポフィス |

一部の天体は日本語名でも検索できます。

## 観測条件の設定

- 地図による観測地点の選択
- 緯度・経度・標高の指定
- 現在地の自動取得（Windows版）
- 観測日時の指定
- 日本標準時（JST）と協定世界時（UTC）の切り替え

macOS版では現在地の自動取得が正常に動作しない場合があります。地図または数値入力で観測地点を指定してください。

## Stellariumとの連携

AstelockはStellariumのRemote Control機能を使用しています。

AstelockからStellariumを起動する際に、必要に応じて以下の初期設定を行います。

- Remote Controlプラグインの有効化
- Remote Controlの自動起動
- 通信ポート8090の設定
- フルスクリーン表示の無効化

Windows版では、インストール時にRemote Controlへの外部からの受信通信を制限するファイアウォール規則を設定します。

macOS版では外部アクセスの遮断を自動設定していません。信頼できるネットワーク環境で利用してください。

これらの処理により、Stellariumの設定ファイルやWindowsのファイアウォール設定が変更される場合があります。

## システム構成

フロントエンドにはFlutter、バックエンドにはPythonとFastAPIを使用しています。

```text
Flutter GUI
    |
    | ローカルHTTP API
    v
Python / FastAPI
    |
    +-- JPL Horizons / SBDB
    |     +-- 天体検索
    |     +-- 軌道要素取得
    |     +-- 赤経・赤緯取得
    |
    +-- Stellarium
          +-- 天体の登録
          +-- 観測地点・日時の設定
          +-- 天体の表示
          +-- マーカー表示・追尾
```

GUIと実処理を分離し、FlutterからローカルAPIを経由してPythonの処理を呼び出す構成です。

配布版ではPythonバックエンドをPyInstallerで実行ファイル化し、Flutterアプリケーションとともに配布しています。

Windows版はInno Setupを用いてインストーラを作成し、macOS版はDMG形式で配布しています。

## 主なファイル・ディレクトリ

以下はmainブランチの主な構成です。

```text
stellarium_neo/
├── api/
│   └── server.py
├── stellarium_neo_gui/
├── installer/
├── docs/
├── app_errors.py
├── app_service.py
├── backend_main.py
├── get_orbit.py
├── jpl_info_overlay.py
├── jpl_to_stel.py
├── main.py
├── observer.py
├── orbit_service.py
├── radec_store.py
├── stellarium_config_service.py
├── stellarium_service.py
├── tracking_service.py
├── test_core.py
├── pyproject.toml
└── uv.lock
```

### GUI・API

| ファイル・ディレクトリ | 役割 |
| --- | --- |
| `stellarium_neo_gui/` | FlutterによるGUI |
| `api/server.py` | GUIから呼び出すFastAPIサーバー |
| `app_service.py` | GUIやAPIから利用する処理の統合 |
| `app_errors.py` | アプリケーションのエラー処理 |

### JPL Horizons・天体データ

| ファイル | 役割 |
| --- | --- |
| `get_orbit.py` | JPLとの通信、天体データの取得 |
| `orbit_service.py` | 天体データの取得・登録・表示に関する処理 |
| `observer.py` | 観測地点の情報管理 |
| `radec_store.py` | 取得した赤経・赤緯データの管理 |

### Stellarium連携

| ファイル | 役割 |
| --- | --- |
| `jpl_to_stel.py` | 軌道要素のStellariumへの登録に関する処理 |
| `stellarium_service.py` | Stellariumの操作 |
| `stellarium_config_service.py` | Stellariumの初期設定 |
| `tracking_service.py` | 天体の追尾処理 |
| `jpl_info_overlay.py` | JPLから取得した天体情報の画面表示 |

### 起動・開発・配布

| ファイル・ディレクトリ | 役割 |
| --- | --- |
| `backend_main.py` | 配布版バックエンドの起動 |
| `main.py` | CLIでの動作確認 |
| `test_core.py` | テストコード |
| `pyproject.toml` | Pythonプロジェクトと依存関係の設定 |
| `uv.lock` | Pythonの依存パッケージのバージョン管理 |
| `installer/` | Windowsインストーラ関連ファイル |
| `docs/` | 公式サイト、利用手順、利用規約など |

## 開発に使用している技術

- Python
- FastAPI
- Flutter / Dart
- uv
- PyInstaller
- Inno Setup（Windows版）

### 外部サービス・ソフトウェア

- JPL Horizons
- JPL Small-Body Database
- Stellarium
- Stellarium Remote Control API
- OpenStreetMap
- OpenTopoData

## ソースコード

- [mainブランチ](https://github.com/Astelock-app/stellarium_neo/tree/main)
- [macOS版 v0.2.0のソースコード](https://github.com/Astelock-app/stellarium_neo/tree/b5af16dad5025b394cf53585de9960f74ef4cba3)

## 開発状況

Windows版およびmacOS版のアプリケーションを開発し、v0.2.0として公開しています。

### 既知の問題・未検証事項

- macOS版の現在地自動取得
- WindowsおよびmacOSでのセキュリティ警告
- 赤経・赤緯の取得間隔とStellarium上の表示更新間隔の違い

## 利用規約・プライバシーポリシー

本ソフトウェアは卒業研究の成果物として無償で公開しています。

天体位置の正確性やソフトウェアの動作、継続的な保守・サポートを保証するものではありません。

利用前に以下の文書をご確認ください。

- [利用規約](docs/TERMS_OF_USE.md)
- [プライバシーポリシー](docs/PRIVACY_POLICY.md)
- [第三者ソフトウェア・サービスに関する通知](docs/THIRD_PARTY_NOTICES.md)

AstelockはNASA/JPLおよびStellariumの公式製品ではありません。


## 開発者向け資料

開発環境の構築、プログラムの変更、配布版の作成および保守・管理については、以下の資料を参照してください。

| 資料 | 内容 |
| --- | --- |
| [システム構成](docs/ARCHITECTURE.md) | プログラム構成、各ファイルの役割、処理の流れ |
| [開発環境構築手順](docs/DEVELOPMENT_SETUP.md) | 開発環境の準備、アプリケーションの起動、テスト |
| [ビルド・配布手順](docs/BUILD_AND_RELEASE.md) | 実行ファイル化、インストーラ作成、GitHub Releasesへの公開 |
| [保守・管理・引き継ぎ](docs/MAINTENANCE.md) | 管理権限、公式サイト、既知の問題、引き継ぎ事項 |