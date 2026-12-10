# Astelockの保守・管理・引き継ぎ

## 1. 概要

本資料では、Astelockの公開後の管理方法、外部サービスの管理、既知の問題および開発担当者の交代に伴う引き継ぎ事項を説明する。

Astelockは卒業研究の成果物として無償で公開している。

継続的な開発、保守、更新およびサポートを保証するものではない。

## 2. プロジェクトの管理情報

| 項目 | 内容 |
| --- | --- |
| アプリケーション名 | Astelock |
| GitHub Organization | Astelock-app |
| リポジトリ名 | stellarium_neo |
| 主な開発ブランチ | main |
| macOS開発ブランチ | macos-support |
| 公開バージョン（2026年12月時点） | v0.2.0 |
| 対応OS | Windows / macOS（Intel） |
| 配布方法 | GitHub Releases |
| 公式サイト | GitHub Pages |

### 主要なURL

GitHub Organization：

https://github.com/Astelock-app

公式リポジトリ：

https://github.com/Astelock-app/stellarium_neo

公式サイト：

https://astelock-app.github.io/stellarium_neo/

Release一覧：

https://github.com/Astelock-app/stellarium_neo/releases

Issue一覧：

https://github.com/Astelock-app/stellarium_neo/issues

## 3. GitHubの管理

### 3.1 Organizationによる管理

本プロジェクトは、卒業後の開発継続を考慮し、個人アカウントからGitHub Organizationへ移行している。

リポジトリの所有者はAstelock-appである。

Organizationへの移行によって、個人アカウントを引き継ぐことなく、別の担当者がプロジェクトを管理できる。

個人のGitHubアカウントやパスワードを共有する必要はない。

### 3.2 管理者の確認

Organizationの管理画面：

https://github.com/orgs/Astelock-app/people

Organization内の主な権限：

| 権限 | 用途 |
| --- | --- |
| Owner | Organization全体の管理 |
| Member | Organizationのメンバー |

リポジトリ単位では、以下の権限が存在する。

| 権限 | 主な用途 |
| --- | --- |
| Read | ソースコードの閲覧 |
| Triage | IssueやPull Requestの整理 |
| Write | ソースコードの変更 |
| Maintain | リポジトリの日常的な管理 |
| Admin | リポジトリの設定・権限管理 |

指導教員など、継続的にプロジェクトを管理する担当者がOrganizationのOwnerになっていることを確認する。

後輩の開発担当者には、担当する作業に必要な権限を付与する。

### 3.3 新しい開発担当者の追加

OrganizationのPeople画面から新しいメンバーを招待する。

招待された担当者は、自身のGitHubアカウントで招待を承認する。

必要に応じてリポジトリへのアクセス権限を付与する。

開発担当者が自身のアカウントで以下の操作を行えることを確認する。

- リポジトリの取得
- ブランチの作成
- コミット
- Push
- Pull Requestの作成

### 3.4 ブランチの管理

mainブランチは、プロジェクトの基本となるソースコードを管理する。

macos-supportブランチには、macOS版の開発および配布に関する変更が存在する。

現在はOS間の実装差分が残っている。

変更内容を確認せずにmacos-supportをmainへマージしないこと。

将来的にソースコードを統合する場合は、Windows版とmacOS版の双方で動作確認を行う。

## 4. 公式サイトの管理

### 4.1 GitHub Pages

公式サイトはGitHub Pagesを使用して公開している。

専用のWebサーバーやデータベースを用意する必要はない。

mainブランチのdocsディレクトリ内のファイルを公開対象としている。

設定はリポジトリのSettingsからPagesを開いて確認する。

### 4.2 公式サイトに関連するファイル

| ファイル | 用途 |
| --- | --- |
| docs/index.html | 公式サイトの本体 |
| docs/images/ | 画像・アイコン |
| docs/sitemap.xml | 検索エンジン用サイトマップ |
| docs/google*.html | Google Search Consoleの所有権確認用ファイル |
| docs内のIndexNow用テキストファイル | BingなどへのURL通知に使用する確認用ファイル |
| docs/TERMS_OF_USE.md | 利用規約 |
| docs/PRIVACY_POLICY.md | プライバシーポリシー |
| docs/THIRD_PARTY_NOTICES.md | 第三者ソフトウェアに関する通知 |
| docs/WINDOWS_SETUP.md | Windows版使用手順 |

検索エンジンの所有権確認やURL通知に使用するファイルは、用途を確認せずに削除しないこと。

### 4.3 公式サイトの更新方法

1. mainブランチの最新版を取得する。
2. 作業用ブランチを作成する。
3. docs/index.htmlや関連ファイルを変更する。
4. ブラウザで表示を確認する。
5. コミットしてPushする。
6. Pull Requestを作成する。
7. mainブランチへマージする。
8. GitHub Pagesのデプロイが完了していることを確認する。
9. 公開されている公式サイトを確認する。

GitHub Actionsからデプロイの実行結果を確認できる。

https://github.com/Astelock-app/stellarium_neo/actions

変更内容がすぐに表示されない場合は、ブラウザのキャッシュやデプロイ状況を確認する。

### 4.4 新しいバージョンの公開時

公式サイトでは、GitHub Releases上の配布ファイルへの直接ダウンロードリンクを使用している。

新しいバージョンを公開した場合は、以下の項目を確認する。

- 公開バージョン番号
- Windows版のダウンロードリンク
- macOS版のダウンロードリンク
- 対応OS
- インストール時の注意事項
- 主な機能
- 動作確認環境
- 既知の問題

README.mdの記載も合わせて確認する。

## 5. 検索エンジンの管理

公式サイトはGoogleおよびBingの検索結果への掲載を目的として、検索エンジンの管理サービスを利用している。

検索エンジンへの登録は、公式サイトの公開自体に必須となるものではない。

### 5.1 Google Search Console

管理サイト：

https://search.google.com/search-console/

登録対象：

https://astelock-app.github.io/stellarium_neo/

サイトマップ：

https://astelock-app.github.io/stellarium_neo/sitemap.xml

主な用途：

- インデックス登録状況の確認
- URL検査
- インデックス登録のリクエスト
- サイトマップの送信
- クロール状況の確認
- 検索結果に関する情報の確認

### 5.2 Google Search Consoleの管理権限

GitHub Organizationへの移行によって、Google Search Consoleの管理権限が自動的に引き継がれるわけではない。

以下の手順で新しい管理者を追加する。

1. Google Search Consoleを開く。
2. Astelockの現在のURLに対応するプロパティを選択する。
3. 設定を開く。
4. ユーザーと権限を開く。
5. ユーザーを追加する。
6. 引き継ぎ先のGoogleアカウントを指定する。
7. 所有者権限を付与する。
8. 引き継ぎ先でアクセスできることを確認する。

長期的な管理を行う担当者は、自身のアカウントでもサイトの所有権確認を行うことが望ましい。

新しい確認済み所有者が利用できることを確認するまでは、既存の所有権確認用ファイルを削除しないこと。

公式ヘルプ：

https://support.google.com/webmasters/answer/7687615

### 5.3 Googleの検索結果の更新

公式サイトの内容やタイトルを変更した場合は、必要に応じてURL検査からインデックス登録をリクエストする。

検索結果のタイトルや説明文には、変更前の情報が一時的に残る場合がある。

インデックス登録をリクエストしても、検索結果が即座に更新されるとは限らない。

### 5.4 Bing Webmaster Tools

管理サイト：

https://www.bing.com/webmasters/

主な用途：

- サイトの登録
- サイトマップの送信
- URL検査
- URL送信
- インデックス登録状況の確認
- SEO関連の問題の確認

Google Search Consoleから登録済みサイトをインポートすることもできる。

### 5.5 Bing Webmaster Toolsの管理権限

Bing Webmaster Toolsについても、GitHubの管理権限とは別に管理する必要がある。

対象サイトのユーザー管理画面から、新しい管理担当者を追加する。

継続的な管理を担当する場合は管理者権限を付与し、引き継ぎ先のアカウントからアクセスできることを確認する。

公式ヘルプ：

https://www.bing.com/webmasters/help/how-to-add-users-to-your-site-account-d5d00364

### 5.6 IndexNow

Bingなどの検索エンジンへページの追加・更新を通知するため、IndexNow用の確認ファイルを配置している。

対象ファイルはdocsディレクトリ内に存在する。

IndexNowの確認ファイルは、公開されることを前提としたものであり、一般的な非公開APIキーやパスワードとは性質が異なる。

IndexNowへの通知によって検索エンジンへの掲載が保証されるわけではない。

### 5.7 Organization移行時の注意事項

移行前のGitHub PagesのURLと移行後のURLは異なる。

古いURLが検索結果に一時的に残る場合がある。

現在の管理対象は以下のURLである。

https://astelock-app.github.io/stellarium_neo/

新たにURLを変更した場合は、以下を確認する。

- GitHub Pagesの公開先
- READMEの公式サイトURL
- 公式サイト内のcanonical URL
- サイトマップ
- Google Search Consoleの登録先
- Bing Webmaster Toolsの登録先
- IndexNowの設定

## 6. 外部サービスの管理

Astelockは以下の外部サービスを使用する。

| サービス | 用途 |
| --- | --- |
| JPL Horizons | 軌道要素・赤経・赤緯の取得 |
| JPL Small-Body Database | 天体検索 |
| OpenStreetMap | 地図表示 |
| OpenTopoData | 標高取得 |

### 6.1 JPL Horizons

https://ssd.jpl.nasa.gov/horizons/

主な関連ファイル：

- get_orbit.py
- orbit_service.py
- observer.py

JPL側でAPIの仕様や出力形式が変更された場合、データ取得処理や解析処理の修正が必要になる可能性がある。

### 6.2 JPL Small-Body Database

https://ssd-api.jpl.nasa.gov/doc/sbdb.html

主な関連ファイル：

- get_orbit.py

天体の名前、小惑星番号、仮符号、SPK-IDなどを照合するために使用する。

日本語天体名の追加はget_orbit.pyのJAPANESE_ALIASESを確認する。

### 6.3 OpenStreetMap

https://www.openstreetmap.org/

主な関連ファイル：

stellarium_neo_gui/lib/widgets/observer_map_picker.dart

地図タイルを取得して観測地点の選択画面を表示する。

地図の利用条件や帰属表示を変更する場合は、OpenStreetMapの利用条件を確認する。

### 6.4 OpenTopoData

https://www.opentopodata.org/

主な関連ファイル：

stellarium_neo_gui/lib/widgets/observer_map_picker.dart

観測地点の標高を取得するために使用する。

現在の実装ではmapzenデータセットを利用する。

標高の取得に失敗した場合は、利用者が数値を入力できる。

### 6.5 APIキーと認証情報

確認した現行の主要な通信処理では、JPL Horizons、SBDB、OpenStreetMap、OpenTopoDataを利用するための個人専用APIキーを要求していない。

ただし、ローカル環境やGitHubの非公開設定などに別途認証情報が存在しないか、引き継ぎ時に確認すること。

将来的にAPIキーや認証情報が必要なサービスを導入する場合は、ソースコードへ直接記載しない。

以下の情報は公開リポジトリやIssueに記載しないこと。

- パスワード
- GitHubのPersonal Access Token
- SSH秘密鍵
- 非公開APIキー
- コード署名用秘密鍵
- 個人の認証情報
- 利用者の詳細な位置情報

必要な場合は、所属組織が認める安全な方法で管理する。

## 7. 利用規約とプライバシーポリシー

### 7.1 管理対象

公開用文書：

- docs/TERMS_OF_USE.md
- docs/PRIVACY_POLICY.md
- docs/THIRD_PARTY_NOTICES.md

Windowsインストーラに同梱する文書：

- installer/legal/TERMS.txt
- installer/legal/PRIVACY.txt
- installer/legal/THIRD_PARTY_NOTICES.txt
- installer/legal/FLUTTER_NOTICES.txt
- installer/legal/PYTHON_NOTICES.txt

### 7.2 文書の変更

利用規約やプライバシーポリシーを変更する場合は、公開用文書とインストーラに同梱する文書との整合性を確認する。

GitHub上の文書を変更しても、すでに公開されているインストーラ内の文書は自動的に更新されない。

次回の配布版作成時に新しい文書を同梱する必要がある。

### 7.3 提供者の変更

Organizationへの移行後も、利用規約およびプライバシーポリシーの提供者欄には、旧個人アカウント名が残っている。

以下のファイルについて、指導教員と相談して提供者の表記を決定する。

- docs/TERMS_OF_USE.md
- docs/PRIVACY_POLICY.md
- installer/legal/TERMS.txt
- installer/legal/PRIVACY.txt

GitHub上のリポジトリ所有権と、著作権や利用規約上の提供者の位置付けは別のものである。

Organizationへの移行のみをもって、著作権や法的責任が自動的に移転したとは判断しないこと。

公開リポジトリであることも、第三者への無条件の再配布や改変版の公開を許可することを意味しない。

引き継ぎに伴う提供者、権利関係および今後の配布方針については、指導教員や所属機関と確認する。

### 7.4 新機能追加時の確認

以下に該当する変更を行った場合は、関連文書の見直しを検討する。

- 外部通信先の追加
- 利用者情報の取得方法の変更
- 位置情報の取り扱いの変更
- ファイルや設定の保存方法の変更
- 新しいライブラリの追加
- セキュリティ設定の変更
- 対応OSの追加
- 配布方法の変更

第三者ライブラリを追加・更新した場合は、ライセンス通知についても確認する。

## 8. セキュリティの管理

### 8.1 Pythonバックエンド

Pythonバックエンドは以下のアドレスで起動する。

```text
127.0.0.1:8000
```

FlutterとPythonの通信は同一端末内で行うことを前提としている。

バックエンドを外部ネットワークへ公開することは想定していない。

現在のAPIに認証機能があることを前提とせず、安易に待ち受けアドレスを0.0.0.0へ変更しないこと。

### 8.2 Stellarium Remote Control

Stellariumとの連携には以下のアドレスを使用する。

```text
http://localhost:8090/api
```

Pythonがlocalhostを接続先としていることと、Stellariumが外部からの通信を受け付けないことは別の問題である。

Stellarium側の待ち受け状態やファイアウォールの設定を確認する必要がある。

### 8.3 Windowsファイアウォール

Windows版のインストーラは、Stellarium Remote Controlへの外部受信通信を制限するファイアウォール規則を作成する。

規則名：

```text
Astelock_Block_RemoteControl_8090
```

関連ファイル：

```text
installer/setup-firewall.ps1
installer/StellariumNeo.iss
```

アンインストール後もファイアウォール規則が残る場合がある。

ファイアウォール規則を変更する場合は、外部アクセスの遮断とローカル通信の両方を確認すること。

### 8.4 macOSの通信制限

macOS版では、Windows版と同等の外部アクセス遮断設定を自動化していない。

利用者には信頼できるネットワーク環境での使用を案内している。

今後の改善事項として、Stellarium Remote Controlを外部ネットワークへ公開しないための設定方法を検討する余地がある。

### 8.5 コード署名

現在の配布版では、一般に信頼された発行元としての正式なコード署名を行っていない。

macOS版の最終配布構成では、アプリケーションへのバックエンド同梱後にアドホック署名を使用する。

Windows版ではSmartScreenやSmart App Control、macOS版ではGatekeeperによる制限が発生する場合がある。

署名の導入を検討する場合は、費用、証明書の管理方法、所属機関の方針などを確認する。

利用者に対して、OS全体のセキュリティ機能を無効化することは推奨しない。

## 9. Stellariumの設定とデータ管理

Astelockは動作に伴い、Stellariumの設定や登録天体情報を変更する。

### 9.1 主な変更対象

| ファイル | 用途 |
| --- | --- |
| config.ini | Stellariumの動作設定 |
| ssystem_minor.ini | 小天体の登録情報 |
| config.ini.bak | 設定ファイルのバックアップ |
| ssystem_minor.ini.bak | 天体登録ファイルのバックアップ |

### 9.2 保存先

Windows：

```text
%APPDATA%\Stellarium\
%APPDATA%\Stellarium\data\
```

macOS：

```text
~/Library/Application Support/Stellarium/
~/Library/Application Support/Stellarium/data/
```

### 9.3 設定変更時の注意

設定ファイルの変更や復元は、原則としてStellariumを終了した状態で行う。

バックアップを復元する場合は、利用者が後から追加した天体や設定が失われる可能性がある。

現在のファイルを別途保存したうえで、必要な変更だけを行う。

Astelockのアンインストールによって、Stellariumの設定や登録済み天体がすべて元の状態へ戻るとは限らない。

## 10. 既知の問題・今後の改善事項

以下は2026年12月時点の開発記録およびソースコードの確認に基づく。

### 10.1 macOS版の現在地取得

macOS版では、位置情報へのアクセス許可を行っても、現在地を正常に取得できない問題が確認されている。

関連ファイル：

- stellarium_neo_gui/lib/widgets/observer_map_picker.dart
- stellarium_neo_gui/macos/Runner/Info.plist
- stellarium_neo_gui/macos/Runner/DebugProfile.entitlements
- stellarium_neo_gui/macos/Runner/Release.entitlements

代替手段として、地図または数値入力によって観測地点を指定できる。

原因については、OSの権限設定、Geolocatorの動作、端末の位置情報サービスなどを切り分けて調査する必要がある。

### 10.2 Apple Siliconへの対応

macOS版v0.2.0はIntel Macで動作確認を行った。

Apple Silicon搭載Macでは動作確認を行っていない。

今後対応する場合は、Flutter GUI、Pythonバックエンド、StellariumのCPUアーキテクチャを確認する。

### 10.3 Windows版のセキュリティ警告

配布版の署名やダウンロード実績などの影響により、SmartScreenやSmart App Controlの制限が発生する場合がある。

正式なコード署名については未対応である。

### 10.4 macOS版の公証

Apple Developer IDを使用した正式な配布用署名とAppleによる公証は行っていない。

そのため、初回起動時などにセキュリティ警告が表示される場合がある。

### 10.5 赤経・赤緯の表示更新間隔

JPL Horizonsからのデータ取得間隔は0.5秒である。

Python側の追尾ループのデフォルト待機間隔は0.1秒である。

ただし、実際の表示更新間隔は以下の要因に依存する。

- Stellariumから取得できる時刻情報
- Remote Control APIの応答時間
- Stellariumスクリプトの実行時間
- Pythonの処理時間
- PCの性能
- Stellariumの時刻進行速度

開発時の観測では、表示が約1秒周期で更新される挙動も確認されている。

実際の表示周期については、今後定量的な測定を行う余地がある。

0.5秒間隔でデータを取得していることは、0.5秒間隔で画面表示が必ず更新されることを意味しない。

### 10.6 Windows・macOS間のソースコード差分

mainブランチとmacos-supportブランチには実装差分が残っている。

主な差分：

- バックエンドの起動確認回数
- バックエンド実行ファイルの配置
- PyInstallerのビルド方式
- Stellariumの初期設定処理
- macOS固有の権限設定

将来的には、両OSで共通化できる処理とOS固有の処理を整理することが望ましい。

ただし、統合によって既存の配布版に不具合が発生しないよう、両OSでの動作確認を行う必要がある。

### 10.7 Stellariumのインストール先

現在のプログラムでは、OSごとの所定のパスを使用してStellariumを起動する。

標準とは異なるディレクトリにStellariumをインストールした場合、正常に起動できない可能性がある。

今後の改善として、実行ファイルの自動探索や利用者によるパス指定などが考えられる。

### 10.8 ファイアウォール規則の管理

Windows版ではインストール時にファイアウォール規則を作成している。

現行のインストーラスクリプトには、アンインストール時に当該規則を削除する専用処理がない。

macOS版では外部アクセス遮断設定を自動化していない。

### 10.9 開発用の旧資料

stellarium_neo_gui/README.txtには、GUIの初期開発時の記述が残っている。

現在実装済みの機能についても未接続と記載されている箇所がある。

現在の仕様を確認する場合は、リポジトリ直下のREADMEと本引き継ぎ資料を優先する。

### 10.10 外部サービスへの依存

JPL Horizons、SBDB、OpenStreetMap、OpenTopoDataなどの仕様変更やサービス停止によって、一部の機能が利用できなくなる可能性がある。

外部サービスの変更に伴う保守対応は必要に応じて検討する。

## 11. 不具合発生時の調査方法

不具合が発生した場合は、最初に原因となる処理を切り分ける。

### 11.1 確認する情報

- Astelockのバージョン
- OSとOSのバージョン
- CPUアーキテクチャ
- Stellariumのバージョン
- 使用した表示モード
- 入力した天体名や番号
- 指定した日時
- エラーメッセージ
- 不具合の再現手順

個人の詳細な位置情報や認証情報は公開Issueに記載しないこと。

### 11.2 原因の切り分け

| 症状 | 主な確認対象 |
| --- | --- |
| GUIが起動しない | Flutter・ビルド成果物 |
| バックエンドに接続できない | backend_service.dart・backend_main.py |
| 天体検索に失敗する | get_orbit.py・SBDB |
| 軌道要素が取得できない | get_orbit.py・Horizons |
| 天体が登録されない | jpl_to_stel.py |
| Stellariumが起動しない | stellarium_service.py |
| 初期設定に失敗する | stellarium_config_service.py |
| 赤経・赤緯が取得できない | get_orbit.py・observer.py |
| マーカーが移動しない | orbit_service.py・tracking_service.py |
| 地図が表示されない | observer_map_picker.dart・OpenStreetMap |
| 標高が取得できない | observer_map_picker.dart・OpenTopoData |

### 11.3 基本的な確認順序

1. Pythonバックエンドが正常に起動するか確認する。
2. Flutterからバックエンドへ接続できるか確認する。
3. JPLのAPIから正常な応答が得られるか確認する。
4. Stellariumの起動とRemote Controlへの接続を確認する。
5. 個別の処理を確認する。

問題の原因を特定する前に、無関係な処理まで変更しないこと。

## 12. Issueの管理

不具合、改善案、新機能の検討などはGitHub Issuesで管理する。

Issueには以下の情報を記載することが望ましい。

- 問題の概要
- 発生条件
- 再現手順
- 期待する動作
- 実際の動作
- 関連するファイル
- 確認した環境

修正を行う場合は作業用ブランチを作成し、Pull Requestから変更内容を確認する。

対応が完了したことを確認した後にIssueを閉じる。

## 13. 卒業時の引き継ぎ

### 13.1 GitHub

- [ ] Organizationの所有者を確認した。
- [ ] 指導教員が必要な管理権限を持っている。
- [ ] 後輩が必要なリポジトリへアクセスできる。
- [ ] Issue・Pull Request・Releaseが残っている。
- [ ] GitHub Pagesを管理できる。
- [ ] Windows版とmacOS版のソースコードの所在を確認した。

### 13.2 検索エンジン

- [ ] Google Search Consoleの管理権限を引き継いだ。
- [ ] Bing Webmaster Toolsの管理権限を引き継いだ。
- [ ] 現在の公式サイトURLが登録されている。
- [ ] サイトマップを確認した。
- [ ] 所有権確認用ファイルを確認した。

### 13.3 技術資料

- [ ] プログラム構成資料を確認した。
- [ ] 開発環境構築手順を確認した。
- [ ] アプリケーションの起動方法を確認した。
- [ ] テストの実行方法を確認した。
- [ ] ビルド方法を確認した。
- [ ] インストーラの作成方法を確認した。
- [ ] GitHub Releasesへの公開方法を確認した。
- [ ] 既知の問題を確認した。

可能であれば、新しい開発担当者が資料を使用して実際にアプリケーションを起動し、不明点や不足している説明を確認する。

### 13.4 利用規約と配布管理

- [ ] 提供者の表記を指導教員と相談した。
- [ ] 著作権や今後の改変・配布方針を確認した。
- [ ] 利用規約を確認した。
- [ ] プライバシーポリシーを確認した。
- [ ] 第三者ライセンスの通知を確認した。
- [ ] READMEとReleaseの説明が配布内容に対応している。
- [ ] ダウンロードリンクが正常に動作する。

### 13.5 認証情報とローカルファイル

- [ ] 個人しか管理していないAPIキーや証明書などがないか確認した。
- [ ] GitHubのSecretsやその他の非公開設定を確認した。
- [ ] 必要な研究用データを引き継いだ。
- [ ] 必要な開発ファイルがローカルPCだけに残っていないか確認した。
- [ ] 引き継ぎに不要な個人情報を除外した。

### 13.6 旧アカウント名の確認

リポジトリのルートディレクトリで以下を実行する。

```bash
git grep -n hotaka-0206
```

旧個人アカウント名が残っている箇所を確認する。

提供者名、著作権に関する記載、過去の開発記録などは、機械的に置換せず、記載の意味を確認すること。

GitHub Releasesの説明文はgit grepの検索対象にならないため、別途確認する。

## 14. 引き継ぎ資料の一覧

| 資料 | 内容 |
| --- | --- |
| README.md | アプリケーション概要 |
| docs/ARCHITECTURE.md | プログラム構成と処理の流れ |
| docs/DEVELOPMENT_SETUP.md | 開発環境構築・起動・テスト |
| docs/BUILD_AND_RELEASE.md | ビルド・インストーラ作成・配布 |
| docs/MAINTENANCE.md | 保守・管理・引き継ぎ |
| docs/WINDOWS_SETUP.md | Windows版の利用手順 |
| docs/TERMS_OF_USE.md | 利用規約 |
| docs/PRIVACY_POLICY.md | プライバシーポリシー |
| docs/THIRD_PARTY_NOTICES.md | 第三者ソフトウェアに関する通知 |

プログラムを変更した場合は、関連する資料も必要に応じて更新する。

## 15. 参考資料

- [GitHub Organizationの管理権限](https://docs.github.com/en/organizations/managing-peoples-access-to-your-organization-with-roles/roles-in-an-organization)
- [GitHub Organizationの所有権移行](https://docs.github.com/en/organizations/managing-organization-settings/transferring-organization-ownership)
- [Google Search Consoleの所有者と権限の管理](https://support.google.com/webmasters/answer/7687615)
- [Bing Webmaster Toolsのユーザー管理](https://www.bing.com/webmasters/help/how-to-add-users-to-your-site-account-d5d00364)
- [README](../README.md)
- [システム構成](ARCHITECTURE.md)
- [開発環境構築手順](DEVELOPMENT_SETUP.md)
- [ビルド・配布手順](BUILD_AND_RELEASE.md)
- [引き継ぎに関するIssue #15](https://github.com/Astelock-app/stellarium_neo/issues/15)
