# Astelockのビルド・配布手順

## 1. 概要

本資料では、Astelockのソースコードから配布用アプリケーションを作成し、GitHub Releasesで公開するまでの手順を説明する。

開発環境の構築については[開発環境構築手順](DEVELOPMENT_SETUP.md)を参照すること。

AstelockはFlutterによるGUIとPythonによるバックエンドから構成される。

配布版ではPythonバックエンドをPyInstallerで実行ファイル化するため、利用者がPythonやFlutterの開発環境を構築する必要はない。

Stellarium本体は別途インストールする必要がある。

## 2. 配布版の構成

| 項目 | Windows | macOS |
| --- | --- | --- |
| GUI | Flutter | Flutter |
| バックエンド | Python / FastAPI | Python / FastAPI |
| 実行ファイル化 | PyInstaller | PyInstaller |
| PyInstallerの方式 | onedir | onefile |
| 配布形式 | EXEインストーラ | DMG |
| 配布ファイル作成 | Inno Setup | hdiutil |

Windows版とmacOS版は、それぞれ対応するOS上でビルドする。

Windows上でmacOS版を作成することや、macOS上でWindows版を作成することは、本資料では想定しない。

## 3. ソースコードの管理

Windows版はmainブランチを基本とする。

macOS版はmacos-supportブランチで開発している。

macOS版v0.2.0の最終配布構成に対応する修正は、以下のコミットに記録されている。

b5af16dad5025b394cf53585de9960f74ef4cba3

https://github.com/Astelock-app/stellarium_neo/commit/b5af16dad5025b394cf53585de9960f74ef4cba3

以前のコミットc06d33c3c0dee3f6102d2e6c4651067ff0b2fb2eでは、macOS版のバックエンドにonedir方式を使用していた。

最終配布版ではonefile方式に変更している。

両OSのソースコードには一部差分が存在するため、再ビルド時には対象OSに対応するソースコードを確認すること。

## 4. Windows版のビルド

### 4.1 ソースコードの準備

リポジトリのルートディレクトリへ移動する。

```powershell
cd "$HOME\pyworks\stellarium_neo"
git status
git branch --show-current
```

配布対象のブランチおよびコミットを確認する。

mainブランチの最新版を配布する場合は、未保存の変更がないことを確認してから以下を実行する。

```powershell
git switch main
git pull origin main
git rev-parse HEAD
```

ビルドに使用したコミットIDは記録しておく。

### 4.2 Pythonの依存関係の準備

```powershell
uv sync --locked
uv run python --version
```

Pythonバックエンドのテストを実行する。

```powershell
uv run python -m unittest test_core -v
```

### 4.3 Pythonバックエンドの実行ファイル化

リポジトリのルートディレクトリで以下を実行する。

```powershell
uv run pyinstaller --noconfirm --clean --onedir --name stellarium_neo_backend backend_main.py
```

PyInstallerによって、以下のファイルおよびディレクトリが生成される。

```text
stellarium_neo/
├── build/
├── dist/
│   └── stellarium_neo_backend/
│       ├── stellarium_neo_backend.exe
│       └── _internal/
└── stellarium_neo_backend.spec
```

起動点にはbackend_main.pyを使用する。

main.pyはCLIでの動作確認用であり、GUI用バックエンドの起動点ではない。

main.specもCLI用であるため、配布用バックエンドのビルドには使用しない。

すでにWindows用のstellarium_neo_backend.specが生成されている場合は、以下の方法でも再ビルドできる。

```powershell
uv run python -m PyInstaller --noconfirm --clean stellarium_neo_backend.spec
```

ただし、他OSで生成されたspecファイルをそのまま使用しないこと。

### 4.4 バックエンド単体の動作確認

```powershell
.\dist\stellarium_neo_backend\stellarium_neo_backend.exe
```

別のPowerShellで以下を実行する。

```powershell
Invoke-RestMethod http://127.0.0.1:8000/api/status
```

successがTrueであることを確認する。

確認後、バックエンドを起動したターミナルでCtrl+Cを入力して停止する。

### 4.5 Flutter GUIのReleaseビルド

```powershell
cd "$HOME\pyworks\stellarium_neo\stellarium_neo_gui"
flutter pub get
flutter analyze
flutter build windows --release
```

ビルド成果物は以下のディレクトリに生成される。

```text
stellarium_neo_gui/build/windows/x64/runner/Release/
```

主な生成物：

- stellarium_neo_gui.exe
- flutter_windows.dll
- 各種プラグインのDLL
- dataディレクトリ

実行ファイルだけではFlutterアプリケーションを動作させることができない。

関連するDLLやdataディレクトリも含めて配布する必要がある。

### 4.6 GUIとバックエンドの統合

リポジトリのルートディレクトリへ戻る。

```powershell
cd "$HOME\pyworks\stellarium_neo"

$release = ".\stellarium_neo_gui\build\windows\x64\runner\Release"
```

バックエンドがすでに同梱されている場合は、Astelockとバックエンドを終了させたうえで、古いバックエンドを削除する。

```powershell
if (Test-Path "$release\backend") {
    Remove-Item "$release\backend" -Recurse -Force
}
```

新しいバックエンドをコピーする。

```powershell
New-Item -ItemType Directory -Force "$release\backend"

Copy-Item ".\dist\stellarium_neo_backend\*" `
    "$release\backend\" -Recurse -Force
```

最終的な構成は以下の通りである。

```text
Release/
├── stellarium_neo_gui.exe
├── flutter_windows.dll
├── 各種プラグインDLL
├── data/
└── backend/
    ├── stellarium_neo_backend.exe
    └── _internal/
```

backendディレクトリの位置や実行ファイル名を変更すると、Flutterからバックエンドを自動起動できなくなる可能性がある。

### 4.7 統合したアプリケーションの動作確認

```powershell
Test-Path "$release\stellarium_neo_gui.exe"
Test-Path "$release\backend\stellarium_neo_backend.exe"
Test-Path "$release\backend\_internal"
Test-Path "$release\data"
```

すべてTrueになることを確認する。

手動起動していたPythonバックエンドを停止し、配布版の自動起動機能を確認する。

```powershell
& "$release\stellarium_neo_gui.exe"
```

主な確認項目：

- GUIが起動する。
- Pythonバックエンドが自動起動する。
- バックエンドに接続できる。
- 天体検索ができる。
- 通常精度モードが動作する。
- 高精度モードが動作する。
- 地図が表示される。
- GUI終了時にバックエンドも終了する。

## 5. Windowsインストーラの作成

### 5.1 Inno Setupの導入

Inno Setupをインストールする。

https://jrsoftware.org/isinfo.php

インストーラ作成にはinstaller/StellariumNeo.issを使用する。

### 5.2 配布用ディレクトリの作成

インストーラは以下のディレクトリ内のファイルを使用する。

```text
release_package/StellariumNeo/
```

このディレクトリはビルド成果物から作成する。

Astelockとバックエンドが終了していることを確認する。

リポジトリのルートディレクトリで以下を実行する。

```powershell
$release = ".\stellarium_neo_gui\build\windows\x64\runner\Release"
$package = ".\release_package\StellariumNeo"
```

以前の配布用ディレクトリがある場合は、古いファイルが混入しないよう別の場所へ退避する。

```powershell
if (Test-Path $package) {
    $stamp = Get-Date -Format "yyyyMMdd-HHmmss"
    Move-Item $package ".\release_package\StellariumNeo-backup-$stamp"
}
```

新しい配布用ディレクトリへコピーする。

```powershell
New-Item -ItemType Directory -Force $package

robocopy $release $package /E /R:2 /W:1

if ($LASTEXITCODE -ge 8) {
    throw "配布用ファイルのコピーに失敗しました。"
}
```

robocopyの終了コードは、0以外でも正常な場合がある。

### 5.3 配布用ディレクトリの確認

```powershell
Test-Path "$package\stellarium_neo_gui.exe"
Test-Path "$package\backend\stellarium_neo_backend.exe"
Test-Path "$package\backend\_internal"
Test-Path "$package\data"
```

すべてTrueであることを確認する。

### 5.4 インストーラ関連ファイル

```text
installer/
├── StellariumNeo.iss
├── setup-firewall.ps1
├── assets/
│   ├── astelock.ico
│   └── astelock-transparent.png
└── legal/
    ├── TERMS.txt
    ├── PRIVACY.txt
    ├── THIRD_PARTY_NOTICES.txt
    ├── FLUTTER_NOTICES.txt
    └── PYTHON_NOTICES.txt
```

| ファイル | 用途 |
| --- | --- |
| StellariumNeo.iss | インストーラの設定 |
| setup-firewall.ps1 | ファイアウォール設定 |
| astelock.ico | インストーラのアイコン |
| TERMS.txt | 利用規約 |
| PRIVACY.txt | プライバシーポリシー |
| THIRD_PARTY_NOTICES.txt | 第三者ソフトウェアに関する通知 |
| FLUTTER_NOTICES.txt | Flutter関連のライセンス通知 |
| PYTHON_NOTICES.txt | Python関連のライセンス通知 |

### 5.5 インストーラ設定の確認

installer/StellariumNeo.issを開く。

v0.2.0では以下の設定を使用している。

```ini
#define MyAppName "Astelock"
#define MyAppVersion "0.2.0"
#define MyAppExeName "stellarium_neo_gui.exe"
```

主なSetup設定：

```ini
AppId=StellariumNeo
DefaultDirName={autopf}\Astelock
OutputDir=Output
OutputBaseFilename=Astelock-Setup-v0.2.0
PrivilegesRequired=admin
ArchitecturesAllowed=x64compatible
SetupIconFile=assets\astelock.ico
```

新しいバージョンを配布する場合は、MyAppVersionおよびOutputBaseFilenameを更新する。

AppIdは既存のアプリケーションとの識別に使用されるため、特別な理由がない限り変更しない。

### 5.6 ファイアウォール設定

Windows版では、Stellarium Remote Controlへの外部からの接続を制限するための設定をインストーラに組み込んでいる。

使用するスクリプト：

```text
installer/setup-firewall.ps1
```

作成するファイアウォール規則：

```text
Astelock_Block_RemoteControl_8090
```

主な設定：

- 対象：Stellariumの実行ファイル
- 通信方向：受信
- プロトコル：TCP
- ローカルポート：8090
- 動作：Block
- 対象プロファイル：Any

インストーラはPrepareToInstall処理でファイアウォール設定用スクリプトを実行する。

設定に失敗した場合は、インストール処理を継続しない構成となっている。

Stellariumがインストールされていない場合も、ファイアウォール設定に失敗するため注意すること。

この処理には管理者権限が必要である。

Pythonバックエンド自体は127.0.0.1:8000で待ち受ける。

ファイアウォールの設定を安易に無効化しないこと。

### 5.7 インストーラのコンパイル

1. Inno Setup Compilerを起動する。
2. installer/StellariumNeo.issを開く。
3. BuildからCompileを選択する。
4. コンパイルが正常に完了することを確認する。

F9キーでもコンパイルできる。

v0.2.0の生成先：

```text
installer/Output/Astelock-Setup-v0.2.0.exe
```

### 5.8 インストール後の動作確認

生成したインストーラを実行する。

既存環境への影響を避けるため、可能であれば別のPCや検証用環境を使用する。

主な確認項目：

- 利用規約が表示される。
- プライバシーポリシーが表示される。
- インストールが完了する。
- スタートメニューから起動できる。
- デスクトップショートカットを作成できる。
- Pythonバックエンドが自動起動する。
- Stellariumと連携できる。
- 通常精度・高精度の両モードが動作する。
- 第三者ライセンスの通知が同梱されている。
- アンインストールできる。

管理者権限のPowerShellからファイアウォール規則を確認する。

```powershell
Get-NetFirewallRule -Name "Astelock_Block_RemoteControl_8090"
```

規則が存在することだけでなく、Stellariumとのローカル通信が正常に動作することも確認する。

可能であれば別端末から外部アクセスが遮断されていることを確認する。

現在のインストーラには、アンインストール時にファイアウォール規則を削除する専用処理は記載されていない。

### 5.9 Windowsのセキュリティ警告

現在のWindows版は、一般に信頼された発行元としてのコード署名を行っていない。

そのため、ダウンロード時やインストール時に以下の警告が表示される場合がある。

- Microsoft Defender SmartScreen
- Smart App Control
- ブラウザによるダウンロード警告

利用者には公式配布元からダウンロードするよう案内する。

警告を回避するためにOS全体のセキュリティ機能を無効化することは推奨しない。

## 6. macOS版のビルド

### 6.1 開発環境

v0.2.0の動作確認環境：

- Intel Mac
- macOS Sonoma 14.8.9

Apple Silicon搭載Macでの動作は未検証である。

必要な開発環境については[開発環境構築手順](DEVELOPMENT_SETUP.md)を参照する。

### 6.2 ソースコードの取得

macOS版の最終配布構成を再現する場合は、以下のコミットを使用する。

```bash
cd ~/pyworks

git clone https://github.com/Astelock-app/stellarium_neo.git stellarium_neo_macos
cd stellarium_neo_macos

git switch --detach b5af16dad5025b394cf53585de9960f74ef4cba3
```

すでに取得済みの場合はgit cloneを省略する。

コードを修正する場合は新しい作業用ブランチを作成する。

### 6.3 Pythonバックエンドの実行ファイル化

```bash
uv sync --locked
uv run python -m unittest test_core -v
```

macOSの最終配布版ではonefile方式を使用する。

```bash
uv run pyinstaller --noconfirm --clean --onefile --name stellarium_neo_backend backend_main.py
```

生成物：

```text
dist/stellarium_neo_backend
```

Windows版のようなディレクトリ形式ではなく、単一の実行ファイルとなる。

生成済みのmacOS用specファイルを使用する場合は、以下の方法でも再ビルドできる。

```bash
uv run python -m PyInstaller --noconfirm --clean stellarium_neo_backend.spec
```

実行ファイルの形式を確認する。

```bash
file dist/stellarium_neo_backend
```

Intel Mac向けのビルドではx86_64向けの実行ファイルであることを確認する。

### 6.4 バックエンド単体の動作確認

```bash
./dist/stellarium_neo_backend
```

別のターミナルで以下を実行する。

```bash
curl http://127.0.0.1:8000/api/status
```

正常な応答を確認後、バックエンドを停止する。

### 6.5 Flutter GUIのReleaseビルド

```bash
cd ~/pyworks/stellarium_neo_macos/stellarium_neo_gui

flutter pub get
flutter analyze

flutter build macos --release --no-pub --build-name=0.2.0 --build-number=1
```

v0.2.0のビルド成果物：

```text
build/macos/Build/Products/Release/Astelock.app
```

アプリケーション名は以下のファイルで設定されている。

```text
macos/Runner/Configs/AppInfo.xcconfig
```

### 6.6 バックエンドの同梱

Flutterプロジェクトのルートディレクトリで以下を実行する。

```bash
APP="build/macos/Build/Products/Release/Astelock.app"

cp ../dist/stellarium_neo_backend "$APP/Contents/MacOS/stellarium_neo_backend"

chmod +x "$APP/Contents/MacOS/stellarium_neo_backend"
```

最終的な主要ファイルの構成：

```text
Astelock.app/
└── Contents/
    ├── Info.plist
    ├── MacOS/
    │   ├── Astelock
    │   └── stellarium_neo_backend
    ├── Frameworks/
    └── Resources/
```

macOS最終配布版では、バックエンドをbackendディレクトリに配置しない。

Flutterの実行ファイルと同じContents/MacOSディレクトリに配置する。

backend_service.dartの_findBackendExecutable関数は、この配置を前提としている。

古いコミットのバックエンド探索処理とは異なるため注意すること。

### 6.7 macOSの権限設定

macOSの権限設定には以下のファイルを使用する。

```text
macos/Runner/DebugProfile.entitlements
macos/Runner/Release.entitlements
macos/Runner/Info.plist
```

現在のRelease.entitlementsでは、主に以下を設定している。

- App Sandboxの無効化
- ネットワーククライアント通信の許可
- 位置情報に関する権限

バックエンド起動やStellarium連携に関係するため、設定を変更する場合は動作を十分に確認すること。

### 6.8 コード署名

バックエンドをアプリケーションへ同梱すると、既存のアプリケーション署名との整合性が失われる場合がある。

同梱後、バックエンドとアプリケーションにアドホック署名を行う。

```bash
codesign --force --sign - "$APP/Contents/MacOS/stellarium_neo_backend"

codesign --force --sign - \
  --entitlements macos/Runner/Release.entitlements \
  "$APP"
```

署名の整合性を確認する。

```bash
codesign --verify --deep --strict --verbose=2 "$APP"
```

エラーがないことを確認する。

この署名はアドホック署名であり、Apple Developer IDを使用した正式な配布用署名やAppleによる公証とは異なる。

### 6.9 アプリケーションの動作確認

手動で起動していたPythonバックエンドを停止する。

```bash
open "$APP"
```

主な確認項目：

- Astelockが起動する。
- Pythonバックエンドが自動起動する。
- 天体検索ができる。
- 通常精度モードが動作する。
- 高精度モードが動作する。
- 地図を使用できる。
- Astelock終了時にバックエンドも停止する。

バックエンドの待ち受け状態は以下のコマンドで確認できる。

```bash
lsof -nP -iTCP:8000 -sTCP:LISTEN
```

macOS版の現在地取得は既知の問題として扱う。

## 7. macOSのDMG作成

### 7.1 配布用ディレクトリの準備

Flutterプロジェクトのルートディレクトリから作業する。

```bash
APP="build/macos/Build/Products/Release/Astelock.app"
STAGING="../build/macos_dmg"
```

古いDMG用の作業ディレクトリが存在する場合は退避する。

```bash
if [ -e "$STAGING" ]; then
  mv "$STAGING" "${STAGING}-backup-$(date +%Y%m%d-%H%M%S)"
fi
```

新しい作業ディレクトリを作成する。

```bash
mkdir -p "$STAGING"

ditto "$APP" "$STAGING/Astelock.app"

ln -s /Applications "$STAGING/Applications"

mkdir -p ../dist/macos
```

DMG内にAstelock.appとApplicationsへのショートカットを配置する。

### 7.2 DMGファイルの生成

```bash
hdiutil create \
  -volname "Astelock" \
  -srcfolder "$STAGING" \
  -ov \
  -format UDZO \
  ../dist/macos/Astelock-Setup-v0.2.0-macOS-Intel.dmg
```

生成先：

```text
dist/macos/Astelock-Setup-v0.2.0-macOS-Intel.dmg
```

-ovは既存の同名ファイルを上書きするため、以前の配布ファイルを残す必要がある場合は事前に退避すること。

### 7.3 DMGの確認

```bash
hdiutil verify ../dist/macos/Astelock-Setup-v0.2.0-macOS-Intel.dmg

hdiutil attach -readonly ../dist/macos/Astelock-Setup-v0.2.0-macOS-Intel.dmg
```

通常、以下にマウントされる。

```text
/Volumes/Astelock/
```

実際のマウント先はhdiutilの出力で確認する。

バックエンドが正しい位置に存在することを確認する。

```bash
ls -l "/Volumes/Astelock/Astelock.app/Contents/MacOS"
```

以下の実行ファイルが存在することを確認する。

- Astelock
- stellarium_neo_backend

アプリケーションの署名を確認する。

```bash
codesign --verify --deep --strict --verbose=2 "/Volumes/Astelock/Astelock.app"
```

確認後、DMGを取り出す。

```bash
hdiutil detach "/Volumes/Astelock"
```

### 7.4 インストール後の確認

DMGからAstelock.appをApplicationsフォルダへコピーする。

実際にApplicationsフォルダから起動し、バックエンド接続やStellarium連携を確認する。

可能であれば開発環境が存在しない別のMacでも動作確認を行う。

### 7.5 macOSのセキュリティに関する注意事項

macOS版はApple Developer IDによる正式な署名および公証を行っていない。

そのため、Gatekeeperによるセキュリティ警告が表示される場合がある。

また、Windows版とは異なり、Stellarium Remote Controlへの外部アクセス遮断は自動設定していない。

信頼できるネットワーク環境で利用すること。

OS全体のセキュリティ機能を無効化することは推奨しない。

## 8. バージョン管理

現在の配布バージョンはv0.2.0である。

新しいバージョンを配布する場合は、以下の記載を確認する。

| ファイル・項目 | 確認内容 |
| --- | --- |
| installer/StellariumNeo.iss | MyAppVersionとOutputBaseFilename |
| stellarium_neo_gui/pubspec.yaml | Flutterのバージョン設定 |
| pyproject.toml | Pythonプロジェクトのバージョン |
| api/server.py | APIのバージョン |
| README.md | ダウンロードリンク・対応環境 |
| docs/index.html | 公式サイトの配布情報 |
| GitHub Releases | タグ・説明文・配布ファイル |

現在は、内部のプロジェクトバージョンと公開バージョンが必ずしも統一されていない。

新しい配布版を作成する際は、それぞれのバージョンの意味を確認し、必要に応じて更新する。

すべてのバージョン番号を機械的に同じ値へ変更する必要はない。

## 9. 配布ファイルのハッシュ値

配布ファイルが意図したファイルであることを確認するため、SHA-256を使用する。

### Windows

```powershell
Get-FileHash ".\installer\Output\Astelock-Setup-v0.2.0.exe" -Algorithm SHA256
```

### macOS

```bash
shasum -a 256 dist/macos/Astelock-Setup-v0.2.0-macOS-Intel.dmg
```

### v0.2.0の公開済みファイル

Windows版：

```text
d30ead77386cda036cc9671261b3e5aaa248623f024dab5d05202e60325d4d3f
```

macOS版：

```text
e1dfec0840017a55ccaf0e17e0870d997e22bdf62cb7345ba4b55d2d0a067d88
```

上記は公開済みv0.2.0の配布ファイルに対応するハッシュ値である。

同じソースコードを使用しても、ビルド日時や開発環境などの違いによって新しい生成物のハッシュ値は異なる場合がある。

新規ビルド時は生成したファイルのハッシュ値を別途記録する。

## 10. GitHub Releasesへの公開

### 10.1 公開前の確認

- [ ] ビルド元のコミットIDを記録した。
- [ ] Pythonのテストを実行した。
- [ ] Flutterの静的解析を実行した。
- [ ] バックエンド単体の動作を確認した。
- [ ] 配布版でバックエンドが自動起動する。
- [ ] Stellariumとの連携が正常に動作する。
- [ ] インストール後の動作を確認した。
- [ ] 利用規約やライセンス関連の記載を確認した。
- [ ] 対応OSと既知の問題を確認した。
- [ ] 配布ファイルのSHA-256を記録した。

### 10.2 Releaseの作成

以下のページを開く。

https://github.com/Astelock-app/stellarium_neo/releases

1. Draft a new releaseを選択する。
2. 配布対象のタグを指定する。
3. タグが参照するコミットまたはブランチを確認する。
4. Releaseのタイトルを入力する。
5. Releaseの説明文を記載する。
6. Windows版およびmacOS版の配布ファイルを追加する。
7. 内容を確認して公開する。

バージョン番号の例：

```text
v0.3.0
```

配布ファイル名の例：

```text
Astelock-Setup-v0.3.0.exe
Astelock-Setup-v0.3.0-macOS-Intel.dmg
```

通常、新しいバージョンは新しいReleaseとして公開する。

過去の配布ファイルを意図せず削除・上書きしないこと。

Windows版とmacOS版でビルド元のコミットが異なる場合は、Release説明文にそれぞれのコミットIDを記載する。

### 10.3 Release説明文

主に以下の項目を記載する。

- アプリケーションの概要
- 対応OS
- ダウンロードファイル
- インストール方法
- 主な変更内容
- 既知の問題
- セキュリティ上の注意事項
- 利用規約とプライバシーポリシー
- ビルド元のソースコード

### 10.4 公開後の確認

GitHub Releasesから配布ファイルを実際にダウンロードする。

公開前の配布ファイルとSHA-256を比較し、アップロードしたファイルとダウンロードしたファイルが一致することを確認する。

可能であればダウンロードしたファイルからインストールし、再度動作を確認する。

## 11. 公式サイトとREADMEの更新

新しいバージョンを公開した場合は、以下のファイルを確認する。

```text
README.md
docs/index.html
```

主な更新項目：

- 公開バージョン番号
- Windows版のダウンロードリンク
- macOS版のダウンロードリンク
- 対応環境
- 追加機能
- 既知の問題
- インストール時の注意事項

GitHub Pagesの公式サイト：

https://astelock-app.github.io/stellarium_neo/

変更をmainブランチへ反映した後、GitHub Pagesのデプロイが完了していることを確認する。

公式サイトから新しい配布ファイルをダウンロードできることも確認する。

## 12. ビルド成果物の管理

以下のファイルやディレクトリはビルドによって生成される。

```text
.venv/
build/
dist/
release_package/
release_verify/
installer/Output/
stellarium_neo_gui/build/
```

これらは原則としてソースコードと一緒にコミットしない。

配布用のEXE、ZIP、DMGなどはGitHub Releasesで管理する。

PyInstallerのspecファイルは再ビルドのために必要な場合がある。

Windows用とmacOS用では設定が異なるため、管理する場合は用途と対応OSが分かるようにする。

## 13. 主なトラブルと対処方法

### バックエンドが起動しない

以下を確認する。

- 実行ファイルが正しい位置に同梱されているか。
- ファイル名がbackend_service.dartの設定と一致しているか。
- ポート8000を別のプログラムが使用していないか。
- バックエンドを単体で起動できるか。
- macOSでは実行権限や署名に問題がないか。

### Flutterアプリケーションが起動しない

WindowsではGUI実行ファイルだけでなく、DLLやdataディレクトリが存在することを確認する。

macOSではアプリケーションの署名とCPUアーキテクチャを確認する。

### ファイルが使用中でコピーできない

AstelockやPythonバックエンドが起動中である可能性がある。

アプリケーションを終了してからコピーやビルドを行う。

### インストーラ作成に失敗する

以下を確認する。

- release_package/StellariumNeoが作成されているか。
- インストーラが参照するファイルが存在するか。
- アイコンファイルが存在するか。
- 利用規約やライセンス関連ファイルが存在するか。
- 使用しているInno Setupがスクリプトに対応しているか。

### macOSのDMGから起動できない

以下を確認する。

- Apple Silicon用とIntel用を混同していないか。
- バックエンドがContents/MacOSに配置されているか。
- 最終配布版のバックエンド探索処理を使用しているか。
- バックエンド同梱後に署名を行ったか。
- codesignによる署名検証が成功するか。
- Gatekeeperによる制限が発生していないか。

## 14. ビルド記録

新しい配布版を作成した場合は、以下の情報を記録することを推奨する。

- 配布バージョン
- ビルド日時
- ビルド担当者
- OSとCPUアーキテクチャ
- GitのコミットID
- Pythonのバージョン
- uvのバージョン
- FlutterとDartのバージョン
- PyInstallerのバージョン
- Inno SetupまたはXcodeのバージョン
- 実行したビルドコマンド
- 配布ファイル名
- SHA-256
- 動作確認結果
- 既知の問題

これらの情報は、後から配布版の動作や不具合を調査する際に必要となる。

## 15. 関連資料

- [README](../README.md)
- [システム構成](ARCHITECTURE.md)
- [開発環境構築手順](DEVELOPMENT_SETUP.md)
- [Windows版使用手順](WINDOWS_SETUP.md)
- [GitHub Releases](https://github.com/Astelock-app/stellarium_neo/releases)
- [PyInstaller公式ドキュメント](https://pyinstaller.org/)
- [Inno Setup公式サイト](https://jrsoftware.org/isinfo.php)
