# Astelockの開発環境構築手順

## 1. 概要

本資料では、Astelockの開発を行うために必要なソフトウェアの導入、開発環境の構築、アプリケーションの起動およびテストの手順を説明する。

配布版を利用するだけの場合、本資料に記載する開発環境の構築は不要である。

## 2. 必要なソフトウェア

| ソフトウェア | 用途 |
| --- | --- |
| Git | ソースコードの取得・バージョン管理 |
| Visual Studio Code | ソースコードの編集 |
| uv | Pythonのバージョン・依存関係の管理 |
| Python 3.14 | バックエンドの実行 |
| Flutter SDK | GUIの開発・実行 |
| Stellarium | 天体の計算・表示 |
| Visual Studio（Windows） | Flutter Windowsアプリのビルド |
| Xcode（macOS） | Flutter macOSアプリのビルド |

Pythonはuvを使用してインストールできるため、別途インストーラを使用する必要はない。

Dart SDKはFlutter SDKに含まれている。

現在のプロジェクトでは以下のバージョン条件が指定されている。

- Python：3.14以上（.python-versionでは3.14を指定）
- Dart：3.9.2以上、4.0.0未満

実際に使用するFlutter SDKは、pubspec.yamlの条件を満たすものを選択する。

### ダウンロード先

- [Git](https://git-scm.com/)
- [Visual Studio Code](https://code.visualstudio.com/)
- [uv](https://docs.astral.sh/uv/)
- [Flutter](https://docs.flutter.dev/)
- [Stellarium](https://stellarium.org/)
- [Visual Studio](https://visualstudio.microsoft.com/)
- [Xcode](https://developer.apple.com/xcode/)

## 3. Windowsの開発環境構築

### 3.1 Gitのインストール

Git for Windowsをインストールする。

インストール後、PowerShellで以下を実行する。

```powershell
git --version
```

バージョンが表示されることを確認する。

### 3.2 Visual Studio Codeのインストール

Visual Studio Codeをインストールする。

以下の拡張機能の導入を推奨する。

- Python
- Dart
- Flutter

PowerShellから以下を実行できることを確認する。

```powershell
code --version
```

### 3.3 uvのインストール

PowerShellで以下を実行する。

```powershell
irm https://astral.sh/uv/install.ps1 | iex
```

インストール後、新しいPowerShellを開いて確認する。

```powershell
uv --version
```

### 3.4 Pythonのインストール

uvを使用してPython 3.14をインストールする。

```powershell
uv python install 3.14
uv python list
```

プロジェクトの仮想環境は後述するuv syncによって作成する。

### 3.5 Visual Studioのインストール

Visual Studio Communityなどをインストールする。

インストール時に「C++によるデスクトップ開発」を選択する。

FlutterのWindowsアプリをビルドするために、MSVC、Windows SDK、CMakeなどの開発ツールが必要となる。

Visual Studio CodeとVisual Studioは別のソフトウェアである。

Visual Studio CodeだけではWindows版Flutterアプリのビルド環境は整わない。

### 3.6 Flutter SDKのインストール

Flutter公式サイトの手順に従ってFlutter SDKをインストールする。

Flutter SDKを配置したディレクトリのbinフォルダを、Windowsの環境変数Pathに追加する。

例えば、Flutter SDKをC:\src\flutterに配置した場合は、以下をPathに追加する。

```text
C:\src\flutter\bin
```

新しいPowerShellを開き、以下を実行する。

```powershell
flutter --version
dart --version
flutter doctor -v
```

Windows開発環境に必要な項目に問題がないことを確認する。

AndroidやWeb向けの開発を行わない場合、それらに関する警告は必ずしも解消する必要はない。

Windowsデスクトップ開発が無効になっている場合は以下を実行する。

```powershell
flutter config --enable-windows-desktop
flutter devices
```

Windowsが実行対象として表示されることを確認する。

### 3.7 Stellariumのインストール

Stellarium公式サイトからWindows版をダウンロードし、インストールする。

現在のプログラムでは以下のパスを使用している。

```text
C:\Program Files\Stellarium\stellarium.exe
```

異なる場所にインストールした場合は、stellarium_service.pyのget_stellarium_exe_path関数を確認する。

初回インストール後はStellariumを一度起動し、通常通り終了する。

これによりStellariumの設定ファイルなどが生成される。

## 4. Windowsでのプロジェクト取得

### 4.1 リポジトリの取得

PowerShellで作業用ディレクトリへ移動する。

以下はユーザーフォルダ内にpyworksというディレクトリを作成する例である。

```powershell
New-Item -ItemType Directory -Force "$HOME\pyworks"
cd "$HOME\pyworks"

git clone https://github.com/Astelock-app/stellarium_neo.git
cd stellarium_neo
```

ブランチと接続先を確認する。

```powershell
git branch --show-current
git remote -v
git status
```

通常はmainブランチを使用する。

すでにリポジトリを取得済みの場合はgit cloneを実行する必要はない。

### 4.2 Python仮想環境の構築

リポジトリのルートディレクトリで以下を実行する。

```powershell
uv sync --locked
```

pyproject.tomlとuv.lockに基づいて、Python仮想環境と依存パッケージが準備される。

仮想環境は通常、以下に作成される。

```text
stellarium_neo/.venv/
```

Pythonのバージョンを確認する。

```powershell
uv run python --version
```

主なPythonパッケージは以下の通りである。

- astropy
- fastapi
- requests
- uvicorn
- numpy
- pandas
- matplotlib
- jupyter
- ipykernel
- pyinstaller（開発用）

依存関係の詳細はpyproject.tomlおよびuv.lockを参照する。

原則として、個別にpip installを実行するのではなくuvを使用する。

### 4.3 Flutterの依存関係の取得

Flutterプロジェクトのディレクトリへ移動する。

```powershell
cd stellarium_neo_gui
flutter pub get
```

Flutterの依存関係はpubspec.yamlおよびpubspec.lockで管理されている。

主なパッケージは以下の通りである。

| パッケージ | 用途 |
| --- | --- |
| http | Python APIや外部サービスとの通信 |
| window_manager | ウィンドウ制御 |
| flutter_map | 地図表示 |
| latlong2 | 緯度・経度の管理 |
| geolocator | 現在地取得 |
| url_launcher | 外部リンクの表示 |

## 5. Windowsでのアプリケーション起動

開発時はPythonバックエンドとFlutter GUIを別々のターミナルから起動する。

配布版ではバックエンドの自動起動機能を使用するが、開発時はバックエンドを手動で起動する方が処理の確認やエラーの調査を行いやすい。

### 5.1 Pythonバックエンドの起動

1つ目のPowerShellを開く。

```powershell
cd "$HOME\pyworks\stellarium_neo"
uv run python backend_main.py
```

バックエンドは以下のアドレスで起動する。

```text
http://127.0.0.1:8000
```

起動中はこのターミナルを閉じないこと。

### 5.2 バックエンドの動作確認

ブラウザで以下のURLを開く。

```text
http://127.0.0.1:8000/api/status
```

正常に起動している場合は以下のJSONが返される。

```json
{
  "success": true,
  "message": "Stellarium Neo backend is running"
}
```

PowerShellから確認する場合は以下を実行する。

```powershell
Invoke-RestMethod http://127.0.0.1:8000/api/status
```

FastAPIのAPI仕様は以下のURLで確認できる。

```text
http://127.0.0.1:8000/docs
```

### 5.3 Flutter GUIの起動

2つ目のPowerShellを開く。

```powershell
cd "$HOME\pyworks\stellarium_neo\stellarium_neo_gui"
flutter run -d windows
```

Astelockの操作画面が表示されることを確認する。

Flutterプロジェクトのルートディレクトリにはpubspec.yamlが存在する。

flutter runは必ずこのディレクトリで実行する。

### 5.4 Stellariumとの接続確認

Astelockから天体の表示処理を実行すると、必要に応じてStellariumが起動する。

Windows版ではStellarium起動時に、連携に必要な設定の一部を自動で行う。

Remote Control APIは以下のアドレスを使用する。

```text
http://localhost:8090/api
```

Stellariumの起動後、以下をブラウザで開くことで接続状態を確認できる。

```text
http://localhost:8090/api/main/status
```

正常に接続できている場合は、Stellariumの状態を表すJSONが返される。

### 5.5 アプリケーションの終了

Flutterを起動したターミナルでqを入力するか、アプリケーションを閉じる。

手動で起動したPythonバックエンドは、Flutterを終了しても自動では停止しない。

Pythonバックエンドを起動したターミナルでCtrl+Cを入力して停止する。

## 6. macOSの開発環境構築

macOS版v0.2.0はIntel Macで開発・動作確認を行った。

動作確認環境：

- Intel Mac
- macOS Sonoma 14.8.9

Apple Silicon搭載Macでの動作は未検証である。

### 6.1 ソースコードについて

現在のmainブランチとmacOS配布版には一部の実装差分が存在する。

macOS版v0.2.0の開発環境を再現する場合は、以下のコミットを参照する。

```text
b5af16dad5025b394cf53585de9960f74ef4cba3
```

ソースコード：

https://github.com/Astelock-app/stellarium_neo/tree/b5af16dad5025b394cf53585de9960f74ef4cba3

mainブランチからそのままmacOS版をビルドすると、配布済みのmacOS版と同じ動作にならない可能性がある。

### 6.2 Xcodeのインストール

Macに対応したXcodeをインストールする。

Xcodeを一度起動し、ライセンスの確認や必要な追加コンポーネントのインストールを行う。

ターミナルで以下を実行する。

```bash
xcode-select --install
```

すでにインストールされている場合は不要である。

Xcodeの開発ツールを確認する。

```bash
xcodebuild -version
xcode-select -p
```

必要に応じて、Xcodeを使用する設定を行う。

```bash
sudo xcode-select -s /Applications/Xcode.app/Contents/Developer
sudo xcodebuild -runFirstLaunch
```

XcodeのバージョンはmacOSおよび使用するFlutter SDKとの互換性を確認して選択する。

### 6.3 GitとVisual Studio Code

Gitが利用できることを確認する。

```bash
git --version
```

Visual Studio Codeをインストールし、必要に応じてPython、Dart、Flutterの拡張機能を導入する。

### 6.4 uvとPythonのインストール

ターミナルで以下を実行する。

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

新しいターミナルを開き、以下を実行する。

```bash
uv --version
uv python install 3.14
```

### 6.5 Flutter SDKのインストール

Flutter公式サイトの手順に従い、MacのCPUに対応したFlutter SDKをインストールする。

Flutter SDKのbinディレクトリをPATHに追加する。

例えば、Flutter SDKを~/development/flutterに配置した場合、zshの設定ファイルに以下を追加する。

```bash
export PATH="$HOME/development/flutter/bin:$PATH"
```

新しいターミナルを開いて確認する。

```bash
flutter --version
dart --version
flutter doctor -v
```

Flutter doctorでCocoaPodsなどの不足が指摘された場合は、公式の案内に従って必要なソフトウェアを導入する。

macOSデスクトップ開発が無効になっている場合は以下を実行する。

```bash
flutter config --enable-macos-desktop
flutter devices
```

### 6.6 Stellariumのインストール

Stellarium公式サイトから、使用するMacに対応したmacOS版をダウンロードする。

Stellarium.appをApplicationsフォルダへ配置する。

現在のプログラムでは以下のパスを使用している。

```text
/Applications/Stellarium.app/Contents/MacOS/Stellarium
```

Stellariumを一度起動し、通常通り終了する。

## 7. macOSでのプロジェクト取得

macOS配布版v0.2.0のソースコードを再現する例を示す。

```bash
mkdir -p ~/pyworks
cd ~/pyworks

git clone https://github.com/Astelock-app/stellarium_neo.git stellarium_neo_macos
cd stellarium_neo_macos

git switch --detach b5af16dad5025b394cf53585de9960f74ef4cba3
```

この状態は特定のコミットを直接参照している。

コードの修正を行う場合は、新しく作業用ブランチを作成する。

```bash
git switch -c feature/macos-development
```

既存のmacos-supportブランチで開発する場合は、配布版との変更差分を確認してから作業する。

### 7.1 Python仮想環境の構築

```bash
uv sync --locked
uv run python --version
```

### 7.2 Flutterの依存関係の取得

```bash
cd stellarium_neo_gui
flutter pub get
```

## 8. macOSでのアプリケーション起動

### 8.1 Pythonバックエンドの起動

1つ目のターミナルで以下を実行する。

```bash
cd ~/pyworks/stellarium_neo_macos
uv run python backend_main.py
```

別のターミナルまたはブラウザから接続状態を確認する。

```bash
curl http://127.0.0.1:8000/api/status
```

### 8.2 Flutter GUIの起動

2つ目のターミナルで以下を実行する。

```bash
cd ~/pyworks/stellarium_neo_macos/stellarium_neo_gui
flutter run -d macos
```

Astelockの操作画面が表示されることを確認する。

### 8.3 macOS固有の注意事項

macOSではアプリケーションの署名、権限設定、ネットワーク通信、現在地取得などについてWindowsとは異なる制約が存在する。

Flutterプロジェクトの以下のファイルも確認対象となる。

```text
stellarium_neo_gui/macos/Runner/Info.plist
stellarium_neo_gui/macos/Runner/DebugProfile.entitlements
stellarium_neo_gui/macos/Runner/Release.entitlements
```

macOS配布版では、現在地取得やネットワーク通信に関連する権限設定を行っている。

ただし、現在地取得が正常に動作しない問題が確認されている。

観測地点は地図または数値入力によって指定できる。

macOS版ではStellarium Remote Controlへの外部アクセス遮断を自動で設定していないため、ネットワーク環境に注意すること。

## 9. PythonのCLIによる動作確認

GUIを使用せずにPython側の機能を確認することもできる。

リポジトリのルートディレクトリで以下を実行する。

```bash
uv run python main.py
```

以下の選択肢が表示される。

1. JPL軌道要素をStellariumへ登録して表示
2. Stellarium標準天体を表示
3. JPLの観測地点別RA/DECを取得してマーカー追尾

CLIはバックエンドの処理や研究用の表示比較などを確認するために使用する。

GUIとCLIは共通のアプリケーションサービスを使用している。

GUIとCLIから同時にStellariumを操作すると処理が競合する可能性があるため、原則として別々に実行する。

## 10. テスト

### 10.1 Pythonのテスト

リポジトリのルートディレクトリで以下を実行する。

```bash
uv run python -m unittest test_core -v
```

test_core.pyには主なPython処理のテストが記載されている。

主な確認対象：

- 天体名や番号の正規化
- 日本語天体名の変換
- HorizonsのCOMMAND生成
- JPLの応答データの解析
- 観測地点情報の処理
- 軌道要素の登録形式への変換
- 赤経・赤緯データの処理
- 座標補間
- Stellariumの時刻変換
- 追尾状態の管理
- エラー処理

一部のテストではモックを使用し、実際のJPL通信やStellarium操作を置き換えている。

テスト結果にエラーがないことを確認する。

### 10.2 Flutterの静的解析

Flutterプロジェクトのルートディレクトリへ移動する。

```bash
cd stellarium_neo_gui
flutter analyze
```

コードの構文、型、静的解析上の問題などを確認する。

### 10.3 Flutterのテスト

```bash
flutter test
```

現在のtest/widget_test.dartでは、通常精度と高精度の表示モードが画面に表示されることなどを確認している。

すべての実機動作を検証できるわけではないため、手動での動作確認も必要となる。

## 11. 手動での動作確認

アプリケーションを起動し、以下の項目を確認する。

### 共通

- [ ] Pythonバックエンドに接続できる。
- [ ] 天体名や番号で検索できる。
- [ ] 観測地点を数値で指定できる。
- [ ] 地図から観測地点を選択できる。
- [ ] 日時を指定できる。
- [ ] JSTとUTCを切り替えられる。

### 通常精度モード

- [ ] JPL Horizonsから軌道要素を取得できる。
- [ ] Stellariumへ天体を登録できる。
- [ ] 指定した観測地点と日時に設定される。
- [ ] 登録済みの天体を再表示できる。
- [ ] 天体の再選択ができる。

### 高精度モード

- [ ] 指定した範囲の赤経・赤緯を取得できる。
- [ ] Stellariumにマーカーが表示される。
- [ ] 時刻の変化に合わせてマーカーが移動する。
- [ ] マーカーの種類を変更できる。
- [ ] 取得範囲外でマーカーが非表示になる。
- [ ] 取得範囲内に戻すと再表示される。
- [ ] 追尾を停止できる。

### OS別

- [ ] Windows版で現在地を取得できる。
- [ ] macOS版で地図による観測地点の選択ができる。
- [ ] バックエンドを正常に終了できる。

macOS版の現在地自動取得は既知の問題として別途扱う。

## 12. 主なエラーと対処方法

### 12.1 uvが認識されない

uvのインストール後にターミナルを開き直す。

解消しない場合はuvのインストール先がPATHに登録されているか確認する。

### 12.2 Pythonパッケージが見つからない

リポジトリのルートディレクトリで以下を実行する。

```bash
uv sync --locked
```

Pythonの実行には原則としてuv runを使用する。

### 12.3 No pubspec.yaml file found

Flutterプロジェクト以外のディレクトリでFlutterコマンドを実行している可能性がある。

stellarium_neo_guiへ移動してから実行する。

```bash
cd stellarium_neo_gui
flutter pub get
```

### 12.4 Pythonバックエンドに接続できない

以下を確認する。

- backend_main.pyが起動しているか。
- 127.0.0.1:8000/api/statusに接続できるか。
- ポート8000を別のプログラムが使用していないか。
- Pythonバックエンドのターミナルにエラーが表示されていないか。

### 12.5 Stellariumに接続できない

以下を確認する。

- Stellariumが所定のパスにインストールされているか。
- Remote Controlプラグインが有効になっているか。
- Remote Controlが起動しているか。
- ポート番号が8090になっているか。
- Stellariumの初期設定が正常に適用されているか。

Stellariumが起動しているにもかかわらずRemote Controlへ接続できない場合は、一度Stellariumを正常に終了してから再実行する。

### 12.6 WindowsでLNK1168が発生する

Flutterアプリケーションが起動したままになっており、実行ファイルを上書きできない可能性がある。

まずアプリケーションを正常に終了する。

終了できない場合はPowerShellで以下を実行する。

```powershell
Get-Process stellarium_neo_gui -ErrorAction SilentlyContinue | Stop-Process -Force
```

その後、Flutterプロジェクトのディレクトリから再実行する。

```powershell
flutter run -d windows
```

### 12.7 Flutterのビルド環境に問題がある

以下を実行して開発環境を確認する。

```bash
flutter doctor -v
```

ビルドキャッシュに起因する問題が疑われる場合は以下を実行する。

```bash
flutter clean
flutter pub get
```

その後、使用しているOSに対応したflutter runを実行する。

## 13. Gitを使用した開発

mainブランチを直接変更せず、作業用ブランチを作成して開発する。

作業開始前：

```bash
git switch main
git pull origin main
git switch -c feature/example
```

変更内容の確認：

```bash
git status
git diff
```

変更したファイルだけをステージングする。

```bash
git add ファイル名
git diff --cached --stat
git commit -m "変更内容"
git push -u origin feature/example
```

GitHub上でPull Requestを作成し、変更内容を確認してからmainブランチへマージする。

マージ後：

```bash
git switch main
git pull origin main
git branch -d feature/example
```

## 14. Gitで管理する際の注意事項

以下のようなファイルは、原則としてそのままコミットしない。

- Pythonの仮想環境
- Flutterのビルド生成物
- 一時ファイル
- インストーラ生成物
- 配布用ZIPやDMG
- 個人PCに依存する設定ファイル
- パスワードや認証情報
- 不要なバックアップファイル

git add .を実行すると、意図しないファイルが追加される可能性がある。

変更対象を確認し、必要なファイルだけをgit addすること。

Flutterの実行や依存関係の取得によって、自動生成されたプラグイン関連ファイルが変更される場合もある。

変更内容が今回の作業に必要か確認してからコミットする。

## 15. 関連資料

- [README](../README.md)
- [システム構成](ARCHITECTURE.md)
- [Windows版のインストール・使用手順](WINDOWS_SETUP.md)
- [Flutter公式ドキュメント](https://docs.flutter.dev/)
- [uv公式ドキュメント](https://docs.astral.sh/uv/)
- [FastAPI公式ドキュメント](https://fastapi.tiangolo.com/)
- [GitHubリポジトリ](https://github.com/Astelock-app/stellarium_neo)
