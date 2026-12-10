# Astelockのシステム構成

## 1. 概要

Astelockは、JPL Horizonsから取得したデータを利用し、地球接近天体の位置をStellariumに表示するアプリケーションである。

フロントエンドにはFlutter、バックエンドにはPythonとFastAPIを使用している。

本資料では、プログラムの構成、各ファイルの役割、主要な処理の流れを説明する。

基本的にmainブランチのソースコードを対象とし、macOS配布版との相違点については別途記載する。

## 2. システム全体の構成

```mermaid
flowchart TD
    User["利用者"] --> GUI["Flutter GUI"]
    GUI -->|"HTTP / JSON :8000"| API["FastAPI"]
    API --> Service["app_service.py"]
    Service --> Orbit["orbit_service.py"]
    Service --> Tracking["tracking_service.py"]
    Tracking --> Orbit
    Service --> Store["radec_store.py"]
    Tracking --> Store
    Orbit --> JPL["get_orbit.py"]
    JPL --> SBDB["JPL SBDB"]
    JPL --> Horizons["JPL Horizons"]
    Orbit --> Catalog["jpl_to_stel.py"]
    Catalog --> INI["ssystem_minor.ini"]
    INI --> Stellarium["Stellarium"]
    Orbit --> Control["stellarium_service.py"]
    Control -->|"Remote Control :8090"| Stellarium
    Orbit --> Overlay["jpl_info_overlay.py"]
    Overlay --> Control
```

FlutterからPythonのローカルAPIを呼び出し、Python側でJPLとの通信やStellariumの操作を行う。

観測地点の地図表示、現在地取得、標高取得などはFlutter側で処理する。

## 3. ディレクトリ構成

```text
stellarium_neo/
├── api/
│   ├── __init__.py
│   └── server.py
├── stellarium_neo_gui/
│   ├── lib/
│   │   ├── main.dart
│   │   ├── screens/
│   │   │   └── home_screen.dart
│   │   ├── services/
│   │   │   ├── api_service.dart
│   │   │   └── backend_service.dart
│   │   └── widgets/
│   │       └── observer_map_picker.dart
│   ├── windows/
│   ├── macos/
│   └── pubspec.yaml
├── installer/
├── docs/
├── app_errors.py
├── app_service.py
├── backend_main.py
├── get_orbit.py
├── jpl_info_overlay.py
├── jpl_to_stel.py
├── main.py
├── main.spec
├── observer.py
├── orbit_service.py
├── radec_store.py
├── stellarium_config_service.py
├── stellarium_service.py
├── tracking_service.py
├── test_core.py
├── pyproject.toml
├── uv.lock
└── README.md
```

主要なファイルとディレクトリのみを記載している。

## 4. フロントエンド

Flutterによる操作画面を担当する。

### main.dart

Flutterアプリケーションの起動処理を行う。

- ウィンドウの初期化
- Pythonバックエンドの起動確認
- バックエンドの自動起動
- HomeScreenの表示
- アプリ終了時の処理

アプリ自身が起動したバックエンドは、ウィンドウ終了時に停止する。

外部から起動されたバックエンドは停止しない。

### screens/home_screen.dart

Astelockのメイン画面を構成する。

- 天体名や番号の入力
- 天体検索
- 表示モードの選択
- 観測地点と日時の設定
- JSTとUTCの切り替え
- JPLデータの取得指示
- Stellariumへの表示指示
- 追尾開始・停止
- マーカーの種類の選択
- 処理結果やエラーメッセージの表示

日時はPython APIへ送信する前にUTCへ変換する。

主な処理はApiServiceを経由してPython側に依頼する。

### services/api_service.dart

FlutterとPython間のHTTP通信を担当する。

接続先は以下の通りである。

```text
http://127.0.0.1:8000
```

入力された情報をJSON形式に変換し、FastAPIへ送信する。

Python側から返された天体情報や処理結果をFlutterで扱える形式に変換する。

通信エラーやバックエンドのエラーもここで処理する。

### services/backend_service.dart

Pythonバックエンドの起動と停止を管理する。

起動時に `/api/status` へ接続し、バックエンドがすでに起動しているか確認する。

未起動の場合は、アプリケーションの実行ファイルがあるディレクトリを基準に、backendディレクトリ内のバックエンド実行ファイルを探して起動する。

Windows版の実行ファイル名：

```text
backend/stellarium_neo_backend.exe
```

macOS版の実行ファイル名：

```text
backend/stellarium_neo_backend
```

開発時にはPythonバックエンドを手動で起動して利用することもできる。

### widgets/observer_map_picker.dart

観測地点を地図上から選択する機能を担当する。

- OpenStreetMapによる地図表示
- 地図上での緯度・経度の取得
- Geolocatorによる現在地取得
- OpenTopoDataによる標高取得
- 観測地点情報の確定

標高の取得に失敗した場合は、利用者が手動で入力できる。

## 5. バックエンド

Pythonによる天体情報の取得、Stellarium操作、追尾処理などを担当する。

### backend_main.py

バックエンドの起動用ファイル。

Uvicornを使用してFastAPIサーバーを起動する。

```text
Host: 127.0.0.1
Port: 8000
```

配布版のバックエンド実行ファイルを作成する際の起動点となる。

### api/server.py

Flutterから呼び出されるFastAPIのエンドポイントを定義する。

主なAPIは以下の通りである。

| メソッド | エンドポイント | 用途 |
| --- | --- | --- |
| GET | /api/status | バックエンドの起動確認 |
| POST | /api/target/inspect | 天体情報の検索 |
| POST | /api/orbit/show | 軌道要素を用いた登録・表示 |
| POST | /api/orbit/reselect | 表示済み天体の再選択 |
| POST | /api/radec/fetch | 赤経・赤緯の時系列取得 |
| GET | /api/radec/session | 取得済みセッションの確認 |
| DELETE | /api/radec/session | セッションとマーカーの削除 |
| POST | /api/tracking/start | 追尾開始 |
| POST | /api/tracking/stop | 追尾停止 |
| GET | /api/tracking/status | 追尾状態の確認 |

APIサーバーの起動中は、同一のStellariumNeoServiceインスタンスを使用する。

これにより、複数のAPIリクエスト間で取得済みの赤経・赤緯データや追尾状態を保持できる。

### app_service.py

アプリケーション全体の処理をまとめるサービス層。

StellariumNeoServiceクラスを定義している。

APIやCLIから呼び出され、必要に応じて天体検索、データ取得、表示、追尾管理などの処理を実行する。

下位の処理で発生した例外をApplicationErrorに変換する役割も持つ。

### app_errors.py

アプリケーション内で発生するエラーを管理する。

Python側で発生した例外を、Flutter側で扱えるエラーコードやメッセージに変換する。

### get_orbit.py

NASA JPLとの通信と、取得した天体情報の解析を担当する。

使用するAPIは以下の2種類である。

- JPL Small-Body Database API（SBDB）
- JPL Horizons API

SBDBは天体情報の検索に使用する。

Horizonsは軌道要素および赤経・赤緯の取得に使用する。

主な関数：

| 関数 | 役割 |
| --- | --- |
| normalize_user_identifier | 入力された天体名や番号の正規化 |
| resolve_small_body | SBDBから天体情報を取得 |
| build_horizons_command | Horizonsへの問い合わせに使用するCOMMANDの生成 |
| fetch_orbital_elements_from_jpl | 軌道要素の取得 |
| fetch_topocentric_radec | 指定日時の観測地点別赤経・赤緯の取得 |
| fetch_topocentric_radec_series | 赤経・赤緯の時系列取得 |
| validate_radec_time_range | 赤経・赤緯の取得時間範囲の検証 |

一部の日本語天体名は、JAPANESE_ALIASESで定義した対応表を使用して変換する。

### orbit_service.py

天体情報の取得からStellariumへの表示までの処理をまとめる。

通常精度モードと高精度モードの主要な処理を実装している。

主な関数：

| 関数 | 役割 |
| --- | --- |
| inspect_jpl_target | 天体情報と登録状態の確認 |
| prepare_jpl_target | 軌道要素の取得と天体登録の準備 |
| display_prepared_target | 登録済み天体の表示 |
| show_jpl_target | JPL軌道要素による登録・表示 |
| prepare_standard_target | Stellarium標準天体の表示準備 |
| show_standard_target | Stellarium標準天体の表示 |
| prepare_jpl_radec_series_target | 赤経・赤緯の時系列取得 |
| display_jpl_radec_series_start | 取得開始時点の表示 |
| interpolate_radec_series | 指定時刻の赤経・赤緯の補間 |
| track_jpl_radec_series | Stellariumの時刻に合わせた追尾 |

### jpl_to_stel.py

JPL Horizonsから取得した軌道要素をStellariumへ登録する処理を担当する。

Stellariumの天体登録ファイルであるssystem_minor.iniを操作する。

主な関数：

| 関数 | 役割 |
| --- | --- |
| get_ssystem_minor_path | OSごとの登録ファイルのパス取得 |
| make_stellarium_section | Stellarium形式の天体情報の生成 |
| read_objects | 登録されている天体情報の読み込み |
| find_object_by_section_id | 登録済み天体の検索 |
| save_to_stellarium | 天体情報の追加・更新 |

登録ファイルの更新時には、既存ファイルが存在する場合にバックアップを作成する。

バックアップ名はssystem_minor.ini.bakである。

### stellarium_service.py

Stellarium本体の起動や終了、およびRemote Control APIを利用した操作を担当する。

接続先：

```text
http://localhost:8090/api
```

主な処理：

- Stellariumの起動・終了・再起動
- 観測日時の取得と設定
- 観測地点の設定と確認
- 天体の選択
- 視点の移動
- 視野角の設定
- Stellariumスクリプトの実行
- マーカーの表示・更新・削除
- 天体名ラベルの表示・削除

### stellarium_config_service.py

Stellariumのconfig.iniを操作し、連携に必要な初期設定を行う。

主な変更項目：

- Remote Controlプラグインの有効化
- Remote Controlの自動起動
- 通信ポート8090の設定
- フルスクリーン表示の無効化

変更前の設定ファイルをconfig.ini.bakとして保存する処理がある。

macOS配布版とmainブランチでは、対応するOSや設定ファイルの探索方法に違いがある。

### observer.py

観測地点を表すObserverLocationクラスを定義する。

緯度、経度、標高、地点名などを保持する。

JPL Horizonsへ送信する観測地点情報の形式への変換も行う。

FlutterおよびPython内では標高をメートル単位で扱い、Horizonsへの送信時にキロメートル単位に変換する。

### radec_store.py

取得した赤経・赤緯の時系列データを管理する。

現在の実装ではMemoryRaDecSessionStoreを使用し、データをPythonのメモリ上に保持する。

- 取得済みデータの保存
- セッションIDによる取得
- 現在のセッションの取得
- セッションの削除

バックエンドが終了すると、保存された時系列データは失われる。

### tracking_service.py

赤経・赤緯の追尾処理を管理する。

RaDecTrackingManagerクラスを定義している。

取得済みセッションを使用して追尾処理を別スレッドで実行する。

追尾の開始、停止、状態管理を担当する。

実際の座標補間やマーカー更新はorbit_service.pyで行う。

### jpl_info_overlay.py

Stellarium上にJPLから取得した情報を表示するためのスクリプトを生成する。

主に高精度モードで使用する。

### main.py

CLIでの動作確認用ファイル。

Flutter GUIとは別に、Python側の機能を確認する際に使用する。

### test_core.py

主要なPython処理を確認するためのテストコード。

## 6. アプリケーションの起動

```mermaid
sequenceDiagram
    participant U as 利用者
    participant F as Flutter
    participant B as BackendService
    participant P as Python API

    U->>F: Astelockを起動
    F->>B: ensureRunning()
    B->>P: GET /api/status
    alt バックエンドが未起動
        B->>B: 実行ファイルを検索
        B->>P: バックエンドを起動
        B->>P: 起動状態を確認
    end
    F->>F: HomeScreenを表示
```

この段階では、必ずしもStellarium本体は起動しない。

天体表示など、Stellariumが必要となる処理の実行時に起動確認を行う。

## 7. 天体検索

天体検索にはJPL SBDB APIを使用する。

```mermaid
flowchart TD
    A["天体名・番号などを入力"] --> B["home_screen.dart"]
    B --> C["api_service.dart"]
    C --> D["POST /api/target/inspect"]
    D --> E["app_service.inspect_target"]
    E --> F["orbit_service.inspect_jpl_target"]
    F --> G["get_orbit.resolve_small_body"]
    G --> H["JPL SBDB API"]
    H --> I["天体情報を解析"]
    I --> J["Stellariumへの登録状態を確認"]
    J --> K["Flutterへ結果を返す"]
```

入力された天体名や番号を正規化し、SBDBから天体情報を取得する。

取得した情報から、Horizonsへの問い合わせに使用するCOMMANDやStellariumでの登録名を生成する。

例えばアポフィスの場合、以下のような形式で検索できる。

- Apophis
- 99942
- 2004 MN4
- 2099942
- アポフィス

小惑星番号が確定した天体では、HorizonsのCOMMANDとして `99942;` のような形式を使用する。

仮符号を使用する場合は `DES=仮符号;` の形式を使用する。

現在の天体登録処理は小惑星を対象としている。

## 8. 通常精度モード

通常精度モードではJPL Horizonsから軌道要素を取得し、Stellariumへ登録する。

位置の計算はStellarium側で行う。

```mermaid
flowchart TD
    A["JPL軌道要素取得を選択"] --> B["POST /api/orbit/show"]
    B --> C["app_service.show_jpl_orbit_target"]
    C --> D["orbit_service.show_jpl_target"]
    D --> E["prepare_jpl_target"]
    E --> F["JPL Horizonsから軌道要素取得"]
    F --> G["Stellarium形式に変換"]
    G --> H["ssystem_minor.iniを更新"]
    H --> I["Stellariumを再起動"]
    I --> J["観測地点・日時を設定"]
    J --> K["天体を選択・表示"]
```

### 8.1 軌道要素の取得

JPL Horizonsへの問い合わせでは、主に以下の設定を使用する。

| 項目 | 設定 |
| --- | --- |
| EPHEM_TYPE | ELEMENTS |
| CENTER | @sun |
| OUT_UNITS | AU-D |
| CSV_FORMAT | YES |

指定した基準日時から1分後まで、1分間隔で問い合わせを行う。

取得結果の最初のデータ行から軌道要素を取り出す。

### 8.2 Stellariumへ登録する軌道要素

| 軌道要素 | Stellariumの設定項目 |
| --- | --- |
| 元期 | orbit_Epoch |
| 離心率 | orbit_Eccentricity |
| 軌道傾斜角 | orbit_Inclination |
| 昇交点黄経 | orbit_AscendingNode |
| 近日点引数 | orbit_ArgOfPericenter |
| 平均近点角 | orbit_MeanAnomaly |
| 平均運動 | orbit_MeanMotion |
| 軌道長半径 | orbit_SemiMajorAxis |

元期はJD TDB、距離はau、角度は度を使用する。

必要に応じて絶対等級、アルベド、傾斜パラメータなども登録する。

### 8.3 取得モード

| fetch_mode | 動作 |
| --- | --- |
| auto | 未登録の場合のみ軌道要素を取得 |
| force | 軌道要素を取得し、登録情報を更新 |
| never | 登録済みの情報を使用 |

GUIの「JPL軌道要素取得」ではforceを使用する。

「Stellarium表示」ではneverを使用する。

登録済み情報を使用する場合、新たに軌道要素を取得しない。

ただし、天体情報の確認のためにSBDBへ問い合わせる処理は行われる。

## 9. 高精度モード

高精度モードでは、観測地点と時間範囲を指定してJPL Horizonsから赤経・赤緯の時系列を取得する。

取得した座標を使用してStellarium上にマーカーを表示する。

天体登録ファイルの更新は必要ない。

```mermaid
flowchart TD
    A["JPL RA/Dec取得を選択"] --> B["POST /api/radec/fetch"]
    B --> C["app_service.fetch_radec_session"]
    C --> D["prepare_jpl_radec_series_target"]
    D --> E["JPL Horizonsから時系列を取得"]
    E --> F["開始時点のマーカーを表示"]
    F --> G["時系列データをメモリに保存"]
    G --> H["セッションIDを返す"]
    H --> I["POST /api/tracking/start"]
    I --> J["追尾処理を開始"]
```

### 9.1 赤経・赤緯の取得条件

| 項目 | 設定 |
| --- | --- |
| EPHEM_TYPE | OBSERVER |
| CENTER | coord@399 |
| COORD_TYPE | GEODETIC |
| SITE_COORD | 観測地点の経度・緯度・標高 |
| QUANTITIES | 45 |
| REF_SYSTEM | ICRF |
| ANG_FORMAT | DEG |
| APPARENT | AIRLESS |
| TIME_TYPE | UT |
| TIME_DIGITS | FRACSEC |
| EXTRA_PREC | YES |

取得間隔は0.5秒、最大取得時間は12時間である。

長時間の取得では、1時間ごとに分割して問い合わせを行う。

分割されたデータの境界で時刻が重複する場合は、重複した点を削除する。

取得後はデータ点数と先頭・末尾の時刻が想定通りであることを確認する。

12時間分を0.5秒間隔で取得した場合、開始点と終了点を含めて86401点となる。

### 9.2 追尾処理

```mermaid
flowchart TD
    A["追尾開始"] --> B["Stellariumの現在時刻を取得"]
    B --> C{"取得範囲内か"}
    C -->|はい| D["赤経・赤緯を補間"]
    D --> E["マーカー位置を更新"]
    C -->|いいえ| F["マーカーを非表示"]
    E --> G{"停止要求があるか"}
    F --> G
    G -->|いいえ| H["指定間隔だけ待機"]
    H --> B
    G -->|はい| I["マーカーと情報表示を削除"]
    I --> J["追尾終了"]
```

Stellariumの時刻を取得し、その時刻に対応する赤経・赤緯を補間する。

補間には前後の取得データを用いた線形補間を使用する。

赤経については0度と360度の境界をまたぐ場合も考慮する。

追尾処理のデフォルト待機間隔は0.1秒である。

ただし、JPLからのデータ取得間隔、追尾ループの待機間隔、Stellariumの実際の表示更新間隔はそれぞれ異なる。

Stellarium上の情報表示はマーカーの更新とは別に制御されている。

取得時間範囲外に移動した場合は、マーカーと情報表示を削除し、追尾ループ自体は継続する。

時刻を取得範囲内に戻すとマーカーを再表示する。

## 10. Stellarium標準天体

Python側にはStellarium標準天体を表示する処理も実装されている。

主な関数は以下の通りである。

- prepare_standard_target
- show_standard_target

これらは登録済みの標準天体を検索し、表示するための処理である。

現在のmainブランチのFlutter GUIでは、通常精度と高精度の2種類のモードを提供している。

通常精度モードはStellarium標準の軌道要素ではなく、JPL Horizonsから取得した軌道要素を使用する。

研究上の比較対象であるStellarium標準表示と、Astelockの通常精度モードを混同しないこと。

## 11. 通信と外部サービス

| 接続先 | 接続元 | 用途 |
| --- | --- | --- |
| 127.0.0.1:8000 | Flutter | Python APIとの通信 |
| localhost:8090 | Python | Stellariumの操作 |
| ssd-api.jpl.nasa.gov | Python | SBDBによる天体検索 |
| ssd.jpl.nasa.gov | Python | Horizonsによるデータ取得 |
| tile.openstreetmap.org | Flutter | 地図表示 |
| api.opentopodata.org | Flutter | 標高取得 |

Python APIはループバックアドレスで起動する。

StellariumのRemote Controlについては、OSや設定によって外部アクセスに関する扱いが異なるため注意が必要である。

## 12. OSによる違い

### 12.1 Stellariumの実行ファイル

Windows：

```text
C:\Program Files\Stellarium\stellarium.exe
```

macOS：

```text
/Applications/Stellarium.app/Contents/MacOS/Stellarium
```

### 12.2 天体登録ファイル

Windows：

```text
%APPDATA%\Stellarium\data\ssystem_minor.ini
```

macOS：

```text
~/Library/Application Support/Stellarium/data/ssystem_minor.ini
```

### 12.3 配布形式

| 項目 | Windows | macOS |
| --- | --- | --- |
| GUI | Flutter | Flutter |
| バックエンド | PyInstaller | PyInstaller |
| 配布形式 | EXEインストーラ | DMG |
| インストーラ作成 | Inno Setup | DMG作成処理 |
| 現在地取得 | 対応 | 動作保証対象外 |
| Remote Controlへの外部アクセス遮断 | インストール時に設定 | 自動設定なし |

### 12.4 ソースコードの相違点

macOS版v0.2.0は以下のコミットを配布元としている。

https://github.com/Astelock-app/stellarium_neo/tree/b5af16dad5025b394cf53585de9960f74ef4cba3

mainブランチとmacOS配布版のソースコードには相違点がある。

確認済みの主な相違点：

- バックエンドの起動確認回数
- Stellariumの起動状態確認
- Stellariumの初期設定の対応OS
- OSごとの設定ファイルの探索処理

mainブランチではバックエンドの起動確認を30回繰り返す。

macOS配布版では、macOS環境における起動確認回数を150回に変更している。

また、macOS配布版ではStellarium起動時の初期設定処理をmacOSにも対応させている。

macOS版の修正や再ビルドを行う場合は、mainブランチだけでなくmacOS配布版のソースコードも確認すること。

## 13. プログラム変更時の方針

- FlutterとPythonの役割を分離する。
- 画面入力と実処理を分離する。
- 実処理は関数として実装する。
- CLIとGUIの両方から利用できる構成を維持する。
- JPL通信、Stellarium操作、ファイル操作を分離する。
- エラーは呼び出し元で扱える形式にする。
- 天体の入力形式を特定の名称や番号のみに限定しない。
- WindowsとmacOSの実装差を考慮する。
- 配布版のソースコードとビルド条件を記録する。
- 機能追加に伴い、無関係な既存機能を変更しない。

## 14. 既知の問題と今後の課題

- macOS版の現在地取得
- Apple Silicon搭載Macでの動作検証
- OSごとのソースコードの差分管理
- セキュリティ警告への対応
- Stellariumの時刻取得と表示更新の実効周期
- 開発環境およびビルド手順の文書化

## 15. 関連資料

- [README](../README.md)
- [公式サイト](https://astelock-app.github.io/stellarium_neo/)
- [Windows版使用手順](WINDOWS_SETUP.md)
- [利用規約](TERMS_OF_USE.md)
- [プライバシーポリシー](PRIVACY_POLICY.md)
- [GitHub Releases](https://github.com/Astelock-app/stellarium_neo/releases)
