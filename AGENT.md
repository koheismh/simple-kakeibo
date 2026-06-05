# AGENT.md - AI開発エージェント向けガイドライン

このドキュメントは、Codex等のAIコーディングエージェントがこのプロジェクトで作業する際の開発ガイドラインを定義する。

## プロジェクト概要

個人向け家計簿Webアプリケーション（Budget Tracker）。
収入・支出をS3バケット上のJSONファイルに記録し、フィルタリングやグラフで可視化するSPA。

- **フロントエンド**: バニラJS SPA（S3静的サイトホスティング）
- **バックエンド**: AWS Lambda（Python 3.12）+ API Gateway
- **データストア**: S3バケット上のJSONファイル（月別分割）
- **グラフ描画**: Chart.js（CDN配信）
- **認証**: なし（シングルユーザー前提）

## 環境制約

### 重要な制約事項

1. **NPMは使用禁止** — フロントエンドにNode.js/NPMベースのツールは一切使わない
2. **ビルドツール不要** — webpack, vite, esbuild等は使用しない
3. **Python 3.12** — バックエンドおよびテスト環境のランタイム
4. **pip install --target** — 依存関係はローカルディレクトリにインストールする（グローバルインストール権限なし）

### 依存関係のインストール

```bash
# 開発用依存関係（テストツール）
pip install --target ./lib pytest hypothesis moto boto3

# テスト実行
python -m pytest tests/ -v

# プロパティテストのみ
python -m pytest tests/ -v -m "property"
```

### フロントエンド外部ライブラリ

- CDN経由でのみ読み込む（例: Chart.js）
- `<script>` タグで直接読み込み、importmap等は使わない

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
│       ├── filter.js
│       ├── line-chart.js
│       ├── bar-chart.js
│       ├── settings.js
│       ├── validator.js
│       └── formatter.js
├── backend/
│   ├── handlers/
│   │   ├── transaction_handler.py
│   │   ├── category_handler.py
│   │   └── settings_handler.py
│   ├── lib/
│   │   ├── models.py
│   │   └── validator.py
│   └── requirements.txt    # 本番用（boto3）
├── tests/
│   ├── test_properties.py  # プロパティベーステスト（hypothesis）
│   ├── test_validator.py   # バリデーションユニットテスト
│   ├── test_handlers.py    # Lambdaハンドラーテスト（moto）
│   └── test_integration.py # 統合テスト
├── requirements.txt        # 開発用（pytest, hypothesis, moto, boto3）
├── pytest.ini
├── deploy.sh
├── AGENT.md               # このファイル
└── README.md
```

## コーディング規約

### Python（バックエンド）

- **命名規則**: snake_case（変数、関数、モジュール名すべて）
- **型ヒント**: 関数の引数と戻り値に型ヒントを付与する
- **データクラス**: `@dataclass` を使用してデータモデルを定義する
- **docstring**: 各モジュール・関数にdocstringを記述する（日本語可）
- **インポート順**: 標準ライブラリ → サードパーティ → プロジェクト内モジュール
- **行の長さ**: 最大100文字を目安
- **文字列**: f-string を優先使用する

```python
# 良い例
def validate_transaction(data: dict) -> ValidationResult:
    """Transaction入力をバリデーションする"""
    errors = []
    ...
    return ValidationResult(valid=len(errors) == 0, errors=errors)
```

### JavaScript（フロントエンド）

- **命名規則**: camelCase（変数、関数）、PascalCase（クラス名のみ）
- **モジュールパターン**: 即時実行関数（IIFE）またはES Modulesは使わず、グローバルオブジェクトに関数を公開する
- **DOM操作**: `document.getElementById`, `document.querySelector` を直接使用
- **イベント**: `addEventListener` を使用
- **非同期処理**: async/await を使用
- **セミコロン**: 必須
- **文字列**: テンプレートリテラル（バッククォート）を優先使用する

```javascript
// 良い例
const BudgetApp = {
  async loadTransactions(yearMonth) {
    const response = await fetch(`${API_BASE}/transactions?months=${yearMonth}`);
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    return response.json();
  }
};
```

### ファイル命名規則

| 対象 | 規則 | 例 |
|------|------|-----|
| Python モジュール | snake_case.py | `transaction_handler.py` |
| JavaScript | kebab-case.js | `transaction-form.js` |
| CSS | kebab-case.css | `styles.css` |
| テストファイル | test_*.py | `test_properties.py` |
| データファイル（S3） | snake_case + 日付 | `transactions_2024-06.json` |
| 設定ファイル（S3） | snake_case.json | `categories.json`, `settings.json` |

## データファイル形式

### Transaction月別ファイル（transactions_YYYY-MM.json）

- ファイル名の `YYYY-MM` 部分は、含まれるTransactionの日付に対応する
- 1つのTransactionは必ず日付に対応する1つの月別ファイルにのみ保存される

```json
{
  "transactions": [
    {
      "id": "UUIDv4文字列",
      "type": "income | expense",
      "amount": 1500,
      "date": "2024-06-15",
      "category": "食費",
      "memo": "ランチ代"
    }
  ]
}
```

### カテゴリファイル（categories.json）

```json
{
  "income": [{"name": "バイト代", "icon": "💼"}],
  "expense": [{"name": "食費", "icon": "🍙"}]
}
```

### 設定ファイル（settings.json）

```json
{
  "defaultCategories": {
    "income": "バイト代",
    "expense": "食費"
  }
}
```

## テスト方針

### テストフレームワーク

- **pytest**: ユニットテスト・統合テスト
- **hypothesis**: プロパティベーステスト（PBT）
- **moto**: AWS S3のモック

### テスト実行

```bash
# 全テスト実行
python -m pytest tests/ -v

# プロパティテストのみ
python -m pytest tests/ -v -m "property"

# ユニットテストのみ
python -m pytest tests/ -v -m "unit"

# 統合テストのみ
python -m pytest tests/ -v -m "integration"
```

### テスト記述ルール

1. **プロパティベーステスト（hypothesis）**
   - `@settings(max_examples=100)` を指定する
   - テスト関数名は `test_property_` プレフィックスで始める
   - コメントで対応する Property 番号と Requirements を記載する
   - ジェネレータ（strategy）は入力空間を適切に制約する

2. **ユニットテスト**
   - 正常系・異常系・境界値を網羅する
   - テスト関数名は `test_` プレフィックスで始め、テスト内容を明確に表す
   - モックは moto のみ使用する（独自のモッククラスは作らない）

3. **統合テスト**
   - `@mock_aws` デコレータでS3をモックする
   - Lambda ハンドラーを直接呼び出してテストする
   - テストデータは各テスト関数内でセットアップする

### テストマーカー

```python
import pytest

@pytest.mark.property
def test_property_transaction_roundtrip():
    ...

@pytest.mark.unit
def test_validate_transaction_valid_input():
    ...

@pytest.mark.integration
def test_save_and_load_transaction():
    ...
```

## API エンドポイント

| メソッド | パス | 説明 |
|---------|------|------|
| GET | /transactions?months=2024-06,2024-07 | 月別Transaction取得 |
| POST | /transactions | Transaction登録 |
| GET | /categories | カテゴリ一覧取得 |
| PUT | /categories | カテゴリ一覧更新 |
| GET | /settings | 設定取得 |
| PUT | /settings | 設定更新 |

## バリデーションルール

| フィールド | 型 | 制約 |
|-----------|------|------|
| id | string | UUIDv4形式、自動生成 |
| type | string | "income" または "expense" |
| amount | int | 1〜9,999,999（正の整数、円単位） |
| date | string | YYYY-MM-DD形式、本日から1年以内〜本日まで |
| category | string | 1〜50文字 |
| memo | string | 0〜100文字（空文字列許容） |

## デプロイ

```bash
# Lambda zipパッケージ作成
bash deploy.sh
```

Lambda関数は `backend/handlers/` と `backend/lib/` をzipに固めてデプロイする。
boto3はLambda環境にプリインストールされているため、本番パッケージには含めなくてよい。

## 注意事項

- フロントエンドのテストはPython側で同等のロジックをテストする方式とする（ブラウザテストは行わない）
- S3のリージョンは `ap-northeast-1` を使用する
- JSON保存時は `ensure_ascii=False` を指定し、日本語をそのまま保存する
- 金額は常に正の整数として保存し、収入/支出の区別は `type` フィールドで行う
- 月別ファイル分割により、1ファイルあたり最大約300件（1日10件×30日）を想定する
