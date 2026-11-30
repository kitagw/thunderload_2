# Thunderload 2

ローカルファイルを Microsoft OneDrive にアップロードする、Kivy/KivyMD 製の Android アプリです。アップロードの進捗を保存するため、中断後に続きから再開できます。

## 主な機能

- 端末内のローカルファイルを一覧表示
- OneDrive へのチャンク式・再開可能なアップロード
- Android フォアグラウンドサービスによるバックグラウンド処理
- ファイル単位の処理状態とアップロード済みバイト数を保存し、停止・エラー後に再開
- ファイル一覧、全体の進捗、ログ、設定をアプリ内で確認
- 撮影日をファイル名または画像の EXIF 情報から判定し、該当情報がない場合は更新日時を使用

## 動作環境

- Python 3.11
- Android（Buildozer / python-for-android で APK をビルド）

デスクトップ環境からも開発用に起動できますが、ファイル参照先など一部の動作は Android と異なります。

## セットアップと起動

```bash
git clone https://github.com/kitagw/thunderload_2.git
cd thunderload_2

python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt

python main.py
```

初回起動時に Microsoft 認証が行われます。アプリ内の設定画面で以下を設定してください。

| 設定 | 内容 |
| --- | --- |
| `client_id` | Microsoft Entra アプリ登録のクライアント ID |
| `authority` | 認証に使用する authority URL |
| `local_path` | Android で読み込むローカルファイルのパス |
| `upload_path` | OneDrive 内のアップロード先フォルダーのパス |

設定値と認証トークンはアプリのリソース領域に JSON ファイルとして保存されます。認証には `User.Read` と `Files.ReadWrite.All` の Graph API スコープを使用します。必要な権限を Microsoft Entra 側で設定してください。

設定画面の値を編集するには、画面上部のロックを解除します。ファイル画面で一覧を確認し、稲妻ボタンからアップロードを開始・停止できます。

## Android APK のビルド

Buildozer と Android SDK/NDK など、Buildozer が必要とする環境を用意したうえで実行します。

```bash
python -m pip install --upgrade Cython python-for-android buildozer
buildozer -v android debug
```

生成物は `bin/` に出力されます。現在の設定では `arm64-v8a` 向けのデバッグ APK をビルドします。

## テスト

```bash
python -m pip install pytest
python -m pytest -q
```

GitHub Actions でも Python 3.11 を使って pytest を実行します。

## プロジェクト構成

| ファイル / ディレクトリ | 役割 |
| --- | --- |
| `main.py` | Kivy アプリのエントリーポイント |
| `thunderload.py`, `thunderload.kv` | 画面、UI イベント、アプリ状態の管理 |
| `service/` | Android バックグラウンドアップロードサービス |
| `driveclient.py` | Microsoft 認証と OneDrive 操作 |
| `localfilestore.py`, `fileinfo.py` | ローカルファイル一覧とファイル情報 |
| `progressmanager.py`, `appstatus.py` | アップロード進捗とアプリ状態の管理 |
| `config.py` | アプリ設定の読み書き |
| `tests/` | pytest テスト |
| `buildozer.spec` | Android アプリのビルド設定 |
