# 家計簿アプリ (Budget Tracker)

個人用の家計簿Webアプリケーション。バイトの給料と主な出費を管理し、お金の推移を視覚的に把握できるシングルユーザー向けSPA。

## 技術スタック

| レイヤー | 技術 |
|---------|------|
| フロントエンド | バニラ JavaScript SPA（S3静的サイトホスティング） |
| バックエンド | Amazon API Gateway + AWS Lambda（Python 3.12） |
| データストア | S3バケット上のJSONファイル（月別分割） |
| グラフ描画 | Chart.js（CDN配信） |
| テスト | pytest + hypothesis + moto |
| パッケージ管理 | pip install --target（NPM不使用） |

## ディレクトリ構成

```
budget-tracker/
├── frontend/
│   ├── index.html
│   ├── css/
│   │   └── styles.css
│   └── js/
│       ├── app.js          # エントリポイント
│       ├── api.js          # API通信
│       ├── store.js        # 状態管理
│       ├── router.js       # タブ切替
│       ├── transaction-form.js
│       ├── transaction-list.js
│       ├── filter.js       # フィルタリングエンジン
│       ├── line-chart.js   # 折れ線グラフ
│       ├── bar-chart.js    # 棒グラフ
│       ├── settings.js     # 設定画面
│       ├── validator.js    # 入力バリデーション
│       └── formatter.js    # 表示フォーマット
├── backend/
│   ├── handlers/
│   │   ├── transaction_handler.py
│   │   ├── category_handler.py
│   │   └── settings_handler.py
│   ├── lib/
│   │   ├── models.py       # データモデル
│   │   └── validator.py    # バリデーション
│   └── requirements.txt    # 本番用依存関係
├── tests/
│   ├── test_properties.py  # プロパティベーステスト
│   ├── test_validator.py   # バリデーションテスト
│   ├── test_handlers.py    # ハンドラーテスト
│   └── test_integration.py # 統合テスト
├── requirements.txt        # 開発用依存関係
├── pytest.ini              # テスト設定
├── deploy.sh               # デプロイスクリプト
└── README.md
```

## セットアップ

### 前提条件

- Python 3.12（ポータブル版可）
- インストール権限不要（pip install --target を使用）
- NPMは使用しない

### 依存関係のインストール

開発用の依存関係（テストツール含む）をローカルディレクトリにインストール:

```bash
pip install --target ./lib pytest hypothesis moto boto3
```

インストール後、テスト実行時にパスを通すため `PYTHONPATH` を設定:

```bash
export PYTHONPATH=./lib:./backend
```

### 本番用依存関係（Lambda向け）

```bash
pip install --target ./package boto3
```

> **Note:** boto3 は Lambda 実行環境にプリインストールされているため、本番デプロイ時は不要な場合があります。

## テスト実行

全テストを実行:

```bash
python -m pytest tests/ -v
```

プロパティベーステストのみ実行:

```bash
python -m pytest tests/ -v -m "property"
```

ユニットテストのみ実行:

```bash
python -m pytest tests/ -v -m "unit"
```

統合テストのみ実行:

```bash
python -m pytest tests/ -v -m "integration"
```

## デプロイ

### Lambda zipパッケージの作成

`deploy.sh` スクリプトを使用してLambda用のzipパッケージを作成:

```bash
bash deploy.sh
```

スクリプトの内容:

1. 依存関係を `./package` ディレクトリにインストール
2. Lambda関数コード（handlers/ + lib/）をパッケージディレクトリにコピー
3. zip ファイル (`lambda-function.zip`) に固める

### 手動デプロイ手順

```bash
# 1. パッケージディレクトリ作成・依存関係インストール
pip install --target ./package boto3

# 2. Lambda関数コードをコピー
cp backend/handlers/*.py ./package/
cp backend/lib/*.py ./package/

# 3. zipパッケージ作成
cd package && zip -r ../lambda-function.zip . && cd ..

# 4. AWS CLIでデプロイ（Lambda関数が既に作成済みの場合）
aws lambda update-function-code \
  --function-name budget-tracker \
  --zip-file fileb://lambda-function.zip
```

### フロントエンドのデプロイ

`frontend/` ディレクトリの内容をS3バケットにアップロード:

```bash
aws s3 sync frontend/ s3://your-bucket-name/ --delete
```

## 環境制約

- **NPM不使用**: 移行先の環境で使えなくなるため、JavaScriptのビルドツールやパッケージマネージャーは使用しない
- **ポータブルPython**: インストール権限がない環境でも動作するよう、`pip install --target` でローカルにパッケージをインストール
- **フレームワーク非依存**: フロントエンドはバニラJavaScriptで実装し、外部依存を最小化
- **CDN利用**: Chart.js はCDN経由で読み込み、ローカルインストール不要
