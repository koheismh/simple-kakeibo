# 技術設計ドキュメント - Budget Tracker

## Overview

個人向け家計簿Webアプリケーションの技術設計。シングルユーザーが収入・支出をS3バケット上のJSONファイルに記録し、フィルタリングやグラフで可視化するSPAアプリケーション。

### システム構成

- **フロントエンド**: S3静的サイトホスティングによるSPA（HTML/CSS/JavaScript）— ビルドツール不要、CDN読み込みのバニラJS
- **バックエンド**: Amazon API Gateway + AWS Lambda（Python 3.12）
- **データストア**: S3バケット上のJSONファイル（月別分割）
- **グラフ描画**: Chart.js（CDN配信）
- **認証**: なし（シングルユーザー前提）
- **パッケージ管理**: `requirements.txt` + `pip install --target`（NPM不使用、インストール権限不要）
- **デプロイ**: Lambda用zipパッケージ方式

### 設計方針

- Codexでの将来的な開発引き継ぎを考慮し、シンプルで明確な構造を維持する
- フレームワーク非依存のバニラJavaScriptで実装し、依存関係を最小化する
- バックエンドはポータブルPythonで開発・テスト可能な構成とする（インストール権限不要の環境を想定）
- フロントエンドとバックエンドの明確な責務分離（APIインターフェース経由）
- モバイルファーストのレスポンシブデザイン
- NPMを使用せず、Python標準エコシステム（pip）のみで開発環境を構築する

### 環境制約

- 移行先の開発環境にはインストール権限がない
- NPMは使用しない（移行後に使えなくなるため）
- ポータブルPythonが利用可能（Lambda開発・テスト）
- フロントエンドはビルドツール不要のバニラJS
- Pythonの依存関係は `pip install --target ./lib` でローカルディレクトリにインストール

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Frontend (S3 Static Hosting)"
        SPA[SPA - HTML/CSS/JS]
        ChartJS[Chart.js CDN]
    end

    subgraph "Backend (AWS)"
        APIGW[API Gateway]
        Lambda[Lambda Functions - Python]
        S3Data[S3 Bucket - Data]
    end

    SPA -->|HTTP REST| APIGW
    APIGW --> Lambda
    Lambda -->|Read/Write JSON| S3Data
    SPA --> ChartJS
```

### Low-Level Architecture

```mermaid
graph TB
    subgraph "S3 Static Hosting"
        index[index.html]
        css[styles.css]
        subgraph "JavaScript Modules"
            app[app.js - エントリポイント]
            api[api.js - API通信]
            store[store.js - 状態管理]
            router[router.js - タブ切替]
            txForm[transaction-form.js]
            txList[transaction-list.js]
            filter[filter.js]
            lineChart[line-chart.js]
            barChart[bar-chart.js]
            settings[settings.js]
            validator[validator.js]
            formatter[formatter.js]
        end
    end

    subgraph "API Gateway"
        GET_TX[GET /transactions]
        POST_TX[POST /transactions]
        GET_CAT[GET /categories]
        PUT_CAT[PUT /categories]
        GET_SET[GET /settings]
        PUT_SET[PUT /settings]
    end

    subgraph "Lambda Functions (Python)"
        txHandler[transaction_handler.py]
        catHandler[category_handler.py]
        setHandler[settings_handler.py]
        models[models.py]
        validatorPy[validator.py]
    end

    subgraph "S3 Data Bucket"
        txFiles["transactions_YYYY-MM.json"]
        catFile["categories.json"]
        setFile["settings.json"]
    end

    app --> api
    app --> store
    app --> router
    txForm --> api
    txList --> api
    filter --> store
    lineChart --> store
    barChart --> store
    settings --> api

    api --> GET_TX
    api --> POST_TX
    api --> GET_CAT
    api --> PUT_CAT
    api --> GET_SET
    api --> PUT_SET

    GET_TX --> txHandler
    POST_TX --> txHandler
    GET_CAT --> catHandler
    PUT_CAT --> catHandler
    GET_SET --> setHandler
    PUT_SET --> setHandler

    txHandler --> txFiles
    catHandler --> catFile
    setHandler --> setFile

    txHandler --> models
    txHandler --> validatorPy
    catHandler --> models
    catHandler --> validatorPy
    setHandler --> models
```

### リクエストフロー

```mermaid
sequenceDiagram
    participant User
    participant SPA
    participant APIGW as API Gateway
    participant Lambda as Lambda (Python)
    participant S3

    User->>SPA: Transaction 登録フォーム入力
    SPA->>SPA: バリデーション（validator.js）
    SPA->>APIGW: POST /transactions
    APIGW->>Lambda: transaction_handler.lambda_handler
    Lambda->>S3: get_object(transactions_YYYY-MM.json)
    S3-->>Lambda: 既存データ（またはNoSuchKey）
    Lambda->>Lambda: Transaction追記
    Lambda->>S3: put_object(transactions_YYYY-MM.json)
    S3-->>Lambda: 保存完了
    Lambda-->>APIGW: 201 Created
    APIGW-->>SPA: Response
    SPA->>SPA: 状態更新・UI反映
    SPA->>User: 完了トースト表示（3秒）
```

## Components and Interfaces

### フロントエンド コンポーネント

#### 1. api.js - API通信モジュール

```typescript
interface ApiClient {
  getTransactions(yearMonth: string): Promise<Transaction[]>;
  getTransactionsByRange(startMonth: string, endMonth: string): Promise<Transaction[]>;
  postTransaction(transaction: TransactionInput): Promise<Transaction>;
  getCategories(): Promise<Categories>;
  putCategories(categories: Categories): Promise<void>;
  getSettings(): Promise<Settings>;
  putSettings(settings: Settings): Promise<void>;
}
```

#### 2. store.js - フロントエンド状態管理

```typescript
interface AppStore {
  transactions: Transaction[];
  categories: Categories;
  settings: Settings;
  filters: FilterState;
  isWriting: boolean;  // 書き込み中フラグ（排他制御）
  writeQueue: Function[];  // 書き込み待ちキュー

  // Actions
  loadInitialData(): Promise<void>;
  addTransaction(tx: TransactionInput): Promise<void>;
  updateFilters(filters: Partial<FilterState>): void;
  updateCategories(categories: Categories): Promise<void>;
  updateSettings(settings: Settings): Promise<void>;
}
```

#### 3. validator.js - フロントエンド入力バリデーション

```typescript
interface ValidationResult {
  valid: boolean;
  errors: { field: string; message: string }[];
}

interface Validator {
  validateTransaction(input: TransactionInput): ValidationResult;
  validateCategory(name: string, type: TransactionType, existingCategories: Category[]): ValidationResult;
  validateDateRange(start: string, end: string): ValidationResult;
}
```

#### 4. filter.js - フィルタリングエンジン

```typescript
interface FilterState {
  type: 'all' | 'income' | 'expense';
  categories: string[];  // 空 = 全カテゴリ
  startDate: string;     // ISO 8601
  endDate: string;       // ISO 8601
}

interface FilterEngine {
  apply(transactions: Transaction[], filters: FilterState): Transaction[];
  getDefaultFilters(): FilterState;
  resetFilters(): FilterState;
}
```

#### 5. formatter.js - 表示フォーマット

```typescript
interface Formatter {
  formatAmount(amount: number, type: TransactionType): string;
  formatDate(dateStr: string): string;
  formatMonthLabel(yearMonth: string): string;
}
```

### バックエンド Lambda ハンドラー（Python）

#### 1. transaction_handler.py

```python
"""Transaction Lambda ハンドラー

GET /transactions?months=2024-06,2024-07
POST /transactions { type, amount, date, category, memo }
"""
import json
import uuid
from typing import Any

def lambda_handler(event: dict, context: Any) -> dict:
    """API Gateway イベントを処理するメインエントリポイント"""
    ...

def handle_get(event: dict) -> dict:
    """月指定でTransactionを取得する
    
    Args:
        event: API Gateway イベント（queryStringParameters.months に "2024-06,2024-07" 形式）
    
    Returns:
        dict: statusCode, headers, body を含むレスポンス
              body は {"transactions": [...]} 形式
    """
    ...

def handle_post(event: dict) -> dict:
    """新規Transactionを登録する
    
    Args:
        event: API Gateway イベント（body に Transaction入力JSON）
    
    Returns:
        dict: statusCode 201, body は {"transaction": {...}} 形式
              バリデーションエラー時は statusCode 400
    """
    ...
```

#### 2. category_handler.py

```python
"""Category Lambda ハンドラー

GET /categories
PUT /categories { income: [...], expense: [...] }
"""
import json
from typing import Any

def lambda_handler(event: dict, context: Any) -> dict:
    """API Gateway イベントを処理するメインエントリポイント"""
    ...

def handle_get(event: dict) -> dict:
    """カテゴリ一覧を取得する
    
    Returns:
        dict: statusCode 200, body は {"income": [...], "expense": [...]} 形式
              ファイル未存在時は初期カテゴリを返却
    """
    ...

def handle_put(event: dict) -> dict:
    """カテゴリ一覧を更新する
    
    Args:
        event: API Gateway イベント（body に Categories JSON）
    
    Returns:
        dict: statusCode 200, body は {"success": true} 形式
    """
    ...
```

#### 3. settings_handler.py

```python
"""Settings Lambda ハンドラー

GET /settings
PUT /settings { defaultCategories: { income: "...", expense: "..." } }
"""
import json
from typing import Any

def lambda_handler(event: dict, context: Any) -> dict:
    """API Gateway イベントを処理するメインエントリポイント"""
    ...

def handle_get(event: dict) -> dict:
    """設定を取得する
    
    Returns:
        dict: statusCode 200, body は Settings JSON
              ファイル未存在時はデフォルト設定を返却
    """
    ...

def handle_put(event: dict) -> dict:
    """設定を更新する
    
    Args:
        event: API Gateway イベント（body に Settings JSON）
    
    Returns:
        dict: statusCode 200, body は {"success": true} 形式
    """
    ...
```

#### 4. models.py - データモデル定義

```python
"""データモデル定義

Transaction, Category, Settings のデータクラスおよびシリアライズ/デシリアライズ機能
"""
from dataclasses import dataclass, asdict
from typing import Optional
import json

@dataclass
class Transaction:
    id: str           # UUIDv4
    type: str         # "income" | "expense"
    amount: int       # 1〜9,999,999（正の整数）
    date: str         # ISO 8601 (YYYY-MM-DD)
    category: str     # 1〜50文字
    memo: str         # 0〜100文字

    def to_dict(self) -> dict:
        """辞書形式に変換"""
        return asdict(self)

    @classmethod
    def from_dict(cls, data: dict) -> 'Transaction':
        """辞書形式から生成"""
        return cls(**data)

    def to_json(self) -> str:
        """JSON文字列にシリアライズ"""
        return json.dumps(self.to_dict(), ensure_ascii=False)

    @classmethod
    def from_json(cls, json_str: str) -> 'Transaction':
        """JSON文字列からデシリアライズ"""
        return cls.from_dict(json.loads(json_str))


@dataclass
class Category:
    name: str         # 1〜50文字
    icon: str         # 絵文字、記号、または空文字列

    def to_dict(self) -> dict:
        return asdict(self)

    @classmethod
    def from_dict(cls, data: dict) -> 'Category':
        return cls(**data)


@dataclass
class Categories:
    income: list      # List[Category]
    expense: list     # List[Category]

    def to_dict(self) -> dict:
        return {
            "income": [c.to_dict() for c in self.income],
            "expense": [c.to_dict() for c in self.expense]
        }

    @classmethod
    def from_dict(cls, data: dict) -> 'Categories':
        return cls(
            income=[Category.from_dict(c) for c in data["income"]],
            expense=[Category.from_dict(c) for c in data["expense"]]
        )

    def to_json(self) -> str:
        return json.dumps(self.to_dict(), ensure_ascii=False)

    @classmethod
    def from_json(cls, json_str: str) -> 'Categories':
        return cls.from_dict(json.loads(json_str))


@dataclass
class Settings:
    default_categories: dict  # {"income": str|None, "expense": str|None}

    def to_dict(self) -> dict:
        return {"defaultCategories": self.default_categories}

    @classmethod
    def from_dict(cls, data: dict) -> 'Settings':
        return cls(default_categories=data.get("defaultCategories", {"income": None, "expense": None}))
```

#### 5. validator.py - バックエンドバリデーション

```python
"""バリデーションモジュール

Transaction, Category のバリデーション関数を提供
"""
import re
import uuid
from datetime import date, timedelta
from typing import List, Tuple

class ValidationResult:
    def __init__(self, valid: bool, errors: List[dict] = None):
        self.valid = valid
        self.errors = errors or []

    def to_dict(self) -> dict:
        return {"valid": self.valid, "errors": self.errors}


def validate_transaction(data: dict) -> ValidationResult:
    """Transaction入力をバリデーションする
    
    Args:
        data: Transaction入力辞書（type, amount, date, category, memo）
    
    Returns:
        ValidationResult: バリデーション結果
    """
    errors = []
    
    # 種別チェック
    tx_type = data.get("type")
    if tx_type not in ("income", "expense"):
        errors.append({"field": "type", "message": "種別は income または expense を指定してください"})
    
    # 金額チェック
    amount = data.get("amount")
    if not isinstance(amount, int) or amount < 1 or amount > 9_999_999:
        errors.append({"field": "amount", "message": "金額は1円〜9,999,999円の範囲で入力してください"})
    
    # 日付チェック
    date_str = data.get("date", "")
    if not _is_valid_date(date_str):
        errors.append({"field": "date", "message": "日付はYYYY-MM-DD形式で、本日から1年以内の日付を入力してください"})
    
    # カテゴリチェック
    category = data.get("category", "")
    if not isinstance(category, str) or len(category) < 1 or len(category) > 50:
        errors.append({"field": "category", "message": "カテゴリは1〜50文字で入力してください"})
    
    # メモチェック
    memo = data.get("memo", "")
    if not isinstance(memo, str) or len(memo) > 100:
        errors.append({"field": "memo", "message": "メモは100文字以内で入力してください"})
    
    return ValidationResult(valid=len(errors) == 0, errors=errors)


def validate_category(name: str, cat_type: str, existing: List[str]) -> ValidationResult:
    """カテゴリ追加をバリデーションする"""
    errors = []
    
    if not isinstance(name, str) or len(name) < 1 or len(name) > 50:
        errors.append({"field": "name", "message": "カテゴリ名は1〜50文字で入力してください"})
    
    if name in existing:
        errors.append({"field": "name", "message": "同じ名前のカテゴリが既に存在します"})
    
    return ValidationResult(valid=len(errors) == 0, errors=errors)


def _is_valid_date(date_str: str) -> bool:
    """日付文字列がYYYY-MM-DD形式で、1年以内〜本日の範囲かチェック"""
    if not isinstance(date_str, str):
        return False
    pattern = r'^\d{4}-\d{2}-\d{2}$'
    if not re.match(pattern, date_str):
        return False
    try:
        year, month, day = map(int, date_str.split('-'))
        d = date(year, month, day)
        today = date.today()
        one_year_ago = today - timedelta(days=365)
        return one_year_ago <= d <= today
    except (ValueError, OverflowError):
        return False
```

### API エンドポイント一覧

| メソッド | パス | 説明 | リクエスト | レスポンス |
|---------|------|------|-----------|-----------|
| GET | /transactions | 月別データ取得 | `?months=2024-06,2024-07` | `{ transactions: [...] }` |
| POST | /transactions | Transaction 登録 | Transaction入力JSON | `{ transaction: {...} }` |
| GET | /categories | カテゴリ一覧取得 | - | `{ income: [...], expense: [...] }` |
| PUT | /categories | カテゴリ一覧更新 | Categories JSON | `{ success: true }` |
| GET | /settings | 設定取得 | - | Settings JSON |
| PUT | /settings | 設定更新 | Settings JSON | `{ success: true }` |

## Data Models

### Transaction

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "type": "expense",
  "amount": 1500,
  "date": "2024-06-15",
  "category": "食費",
  "memo": "ランチ代"
}
```

```python
@dataclass
class Transaction:
    id: str           # UUIDv4
    type: str         # "income" | "expense"
    amount: int       # 1〜9,999,999（正の整数）
    date: str         # ISO 8601 (YYYY-MM-DD)
    category: str     # 1〜50文字
    memo: str         # 0〜100文字
```

### 月別ファイル構造 (transactions_YYYY-MM.json)

```json
{
  "transactions": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "type": "income",
      "amount": 50000,
      "date": "2024-06-25",
      "category": "バイト代",
      "memo": "6月分バイト代"
    },
    {
      "id": "6ba7b810-9dad-11d1-80b4-00c04fd430c8",
      "type": "expense",
      "amount": 1200,
      "date": "2024-06-03",
      "category": "食費",
      "memo": ""
    }
  ]
}
```

### Category

```python
@dataclass
class Category:
    name: str    # 1〜50文字
    icon: str    # 絵文字、記号、または空文字列

@dataclass
class Categories:
    income: List[Category]
    expense: List[Category]
```

### カテゴリファイル構造 (categories.json)

```json
{
  "income": [
    { "name": "バイト代", "icon": "💼" },
    { "name": "お小遣い", "icon": "💰" },
    { "name": "その他", "icon": "" }
  ],
  "expense": [
    { "name": "食費", "icon": "🍙" },
    { "name": "交通費", "icon": "🚃" },
    { "name": "娯楽費", "icon": "🎮" },
    { "name": "日用品", "icon": "🛒" },
    { "name": "通信費", "icon": "📱" },
    { "name": "その他", "icon": "" }
  ]
}
```

### Settings

```python
@dataclass
class Settings:
    default_categories: dict  # {"income": str|None, "expense": str|None}
```

### 設定ファイル構造 (settings.json)

```json
{
  "defaultCategories": {
    "income": "バイト代",
    "expense": "食費"
  }
}
```

### バリデーションルール

| フィールド | 型 | 制約 |
|-----------|------|------|
| id | string | UUIDv4形式、必須 |
| type | string | "income" \| "expense"、必須 |
| amount | int | 正の整数、1〜9,999,999、必須 |
| date | string | YYYY-MM-DD形式、本日から1年以内〜本日まで、必須 |
| category | string | 1〜50文字、必須 |
| memo | string | 0〜100文字、任意（空文字列許容） |

## Correctness Properties

*プロパティとは、システムのすべての有効な実行において真であるべき特性または振る舞いのことです。これは人間が読める仕様と、機械で検証可能な正しさの保証との橋渡しとなります。*

### Property 1: Transaction JSONラウンドトリップ

*For any* 有効なTransactionオブジェクト、JSON形式にシリアライズした後にデシリアライズした結果は、元のTransactionオブジェクトと全フィールドにおいて等価である。

**Validates: Requirements 9.4**

### Property 2: Categories JSONラウンドトリップ

*For any* 有効なCategoriesオブジェクト（収入用・支出用のカテゴリ配列を含む）、JSON形式にシリアライズした後にデシリアライズした結果は、元のCategoriesオブジェクトと等価である。

**Validates: Requirements 10.9**

### Property 3: Transactionバリデーションの正確性

*For any* Transaction入力において、すべてのフィールドが有効範囲内（金額: 1〜9,999,999、日付: 1年以内〜本日、カテゴリ: 1〜50文字、メモ: 0〜100文字、種別: income/expense）であれば受理され、いずれかのフィールドが有効範囲外であれば拒否され、かつ拒否時にはどのフィールドが不正であるかが特定される。

**Validates: Requirements 1.3, 1.5, 1.9, 9.1, 9.5**

### Property 4: フィルタリング結果の正確性

*For any* Transactionリストとフィルタ条件（種別、カテゴリ群、期間）の組み合わせに対して、フィルタリング結果のすべてのTransactionは指定されたすべてのフィルタ条件を同時に満たし、かつ元のリストでフィルタ条件を満たすTransactionはすべて結果に含まれる。

**Validates: Requirements 4.1, 4.2, 4.3, 4.5**

### Property 5: フィルタ結果の日付降順ソート

*For any* フィルタリング後のTransactionリストにおいて、各要素の日付は次の要素の日付以上である（日付降順が保たれている）。

**Validates: Requirements 3.4**

### Property 6: 月別ファイルルーティング

*For any* 有効なTransactionにおいて、その日付フィールドのYYYY-MM部分が、保存先ファイル名 `transactions_YYYY-MM.json` のYYYY-MM部分と一致する。

**Validates: Requirements 8.9, 9.7**

### Property 7: 金額フォーマットのプレフィックス正確性

*For any* Transactionに対して、フォーマッターが出力する金額文字列は、種別が "income" の場合は "+" で始まり、種別が "expense" の場合は "-" で始まる。

**Validates: Requirements 3.2**

### Property 8: カテゴリ追加バリデーション

*For any* カテゴリ名と種別の組み合わせにおいて、カテゴリ名が1〜50文字で同一種別に重複がなければ追加が成功し一覧に含まれる。カテゴリ名が空文字または50文字超であれば拒否され、同一種別に同名のカテゴリが既に存在する場合も拒否される。

**Validates: Requirements 10.1, 10.2, 10.3**

### Property 9: カテゴリ削除の反映

*For any* カテゴリ一覧から1つのカテゴリを削除した場合（一覧が2件以上の時）、削除後の一覧にそのカテゴリが含まれず、一覧の長さが1つ減少する。

**Validates: Requirements 10.4**

### Property 10: アイコン表示ロジック

*For any* Transactionのカテゴリ表示において、対応するカテゴリにアイコンが設定されている場合はそのアイコンが表示文字列に含まれ、アイコンが未設定の場合は種別に応じた "+"/"-" 記号がフォールバックとして使用される。

**Validates: Requirements 10.11, 10.12**

## Error Handling

### フロントエンド エラーハンドリング

| エラーケース | 処理 | ユーザー表示 |
|-------------|------|-------------|
| API通信エラー（ネットワーク断） | リトライなし、エラー状態保持 | 「通信エラーが発生しました。接続を確認してください」 |
| Transaction保存失敗 | 入力データを画面上に保持 | 「保存に失敗しました。もう一度お試しください」+ 再保存ボタン |
| データ読み込み失敗 | 空状態で表示、再読み込み導線 | 「データの読み込みに失敗しました」+ 再読み込みボタン |
| バリデーションエラー | 保存を実行しない | 各フィールドに対応するエラーメッセージ表示 |
| 書き込み中の追加書き込み要求 | キューに追加、先行処理完了を待機 | 保存ボタンをdisabled表示（「保存中...」） |

### バックエンド エラーハンドリング

| エラーケース | HTTPステータス | レスポンス |
|-------------|-------------|-----------|
| リクエストボディ不正 | 400 Bad Request | `{ "error": "VALIDATION_ERROR", "fields": [...] }` |
| S3読み込みエラー | 500 Internal Server Error | `{ "error": "STORAGE_READ_ERROR", "message": "..." }` |
| S3書き込みエラー | 500 Internal Server Error | `{ "error": "STORAGE_WRITE_ERROR", "message": "..." }` |
| ファイル未存在（GETで月指定） | 200 OK | `{ "transactions": [] }`（空配列として返却） |
| 不明なエラー | 500 Internal Server Error | `{ "error": "INTERNAL_ERROR", "message": "..." }` |

### エラー表示ルール

- バリデーションエラー: 該当フィールドの直下にインラインで赤文字表示
- API通信エラー: 画面上部にバナー形式で表示（3秒後に自動消去しない、手動閉じ）
- 成功通知: トースト形式で3秒間表示後に自動消去

## Testing Strategy

### テスト構成

本プロジェクトでは以下のテスト戦略を採用する：

| テスト種別 | ツール | 対象 |
|-----------|--------|------|
| プロパティベーステスト | **pytest + hypothesis** | ビジネスロジック（バリデーション、フィルタリング、シリアライズ） |
| ユニットテスト | **pytest** | 個別コンポーネント、エッジケース、具体的シナリオ |
| APIレベルテスト | **pytest + moto**（S3モック） | Lambda ハンドラー、API通信フロー |

### テスト環境構築

```bash
# 依存関係のインストール（インストール権限不要）
pip install --target ./lib pytest hypothesis moto boto3

# テスト実行
python -m pytest tests/ -v

# プロパティテストのみ実行
python -m pytest tests/ -v -m "property"
```

**設定ファイル**: `pytest.ini` または `pyproject.toml` に以下を設定

```ini
[pytest]
testpaths = tests
markers =
    property: プロパティベーステスト（hypothesis使用）
    unit: ユニットテスト
    integration: 統合テスト（moto使用）
```

### プロパティベーステスト（PBT）

- ライブラリ: **hypothesis**（Python用PBTライブラリ）
- 実行回数: 各プロパティテストにつき最低 **100回**（`@settings(max_examples=100)`）
- タグ形式: `# Feature: budget-tracker, Property {number}: {property_text}`
- 上記Correctness PropertiesのProperty 1〜10に対して、それぞれ1つのプロパティベーステストを実装する
- テストファイル: `tests/test_properties.py`

```python
# テスト例: Property 1 - Transaction JSONラウンドトリップ
from hypothesis import given, settings
from hypothesis import strategies as st

@settings(max_examples=100)
@given(st.builds(Transaction, ...))
def test_transaction_json_roundtrip(tx):
    """Feature: budget-tracker, Property 1: Transaction JSONラウンドトリップ"""
    serialized = tx.to_json()
    deserialized = Transaction.from_json(serialized)
    assert tx == deserialized
```

### ユニットテスト

- デフォルトカテゴリの適用ロジック
- フィルタリセット時の動作
- 日付デフォルト値（未入力時に当日）
- カテゴリ一覧が0件になる削除のブロック
- 空フィルタ結果時のメッセージ表示
- テストファイル: `tests/test_handlers.py`, `tests/test_validator.py`

### APIレベルテスト（統合テスト）

- **moto** ライブラリによるS3モックを使用
- Lambda ハンドラーの正常系・異常系テスト
- Transaction保存 → 読み込みフロー検証
- 書き込み排他制御（キューイング動作）のテスト
- テストファイル: `tests/test_integration.py`

```python
# 統合テスト例: motoを使用したS3モック
import boto3
from moto import mock_aws

@mock_aws
def test_save_and_load_transaction():
    """Transaction保存→読み込みの一貫性テスト"""
    s3 = boto3.client('s3', region_name='ap-northeast-1')
    s3.create_bucket(Bucket='budget-data', ...)
    # Lambda ハンドラーのテスト
    ...
```

### フロントエンドのテスト方針

- フロントエンドの単体テストは **実施しない**（シンプルなバニラJSのため）
- フロントエンドの品質は以下で担保する：
  - バックエンドのAPIレベルテスト（正しいAPIレスポンスの検証）
  - ブラウザでの手動確認
  - バリデーションロジックはバックエンド側のPythonで同等のテストを実施

### テスト対象外

- レスポンシブデザイン（手動確認）
- Chart.jsのレンダリング結果（ライブラリ側の責務）
- S3サービス自体の可用性・パフォーマンス
- フロントエンドJSの単体テスト（API + 手動確認で代替）

### ディレクトリ構成

```
budget-tracker/
├── frontend/
│   ├── index.html
│   ├── css/
│   │   └── styles.css
│   └── js/
│       ├── app.js
│       ├── api.js
│       ├── store.js
│       ├── router.js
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
│   └── requirements.txt
├── tests/
│   ├── test_properties.py
│   ├── test_validator.py
│   ├── test_handlers.py
│   └── test_integration.py
├── requirements.txt          # 開発用依存関係（pytest, hypothesis, moto, boto3）
└── deploy.sh                 # Lambda zipパッケージ作成スクリプト
```

### デプロイ方式

```bash
# Lambda用zipパッケージの作成
#!/bin/bash
# deploy.sh

# 依存関係をパッケージディレクトリにインストール
pip install --target ./package boto3
# Note: boto3はLambda環境にプリインストールされているため本番では不要

# Lambda関数コードをパッケージに追加
cp -r backend/handlers/*.py ./package/
cp -r backend/lib/*.py ./package/

# zipに固める
cd package && zip -r ../lambda-function.zip . && cd ..

echo "lambda-function.zip を作成しました"
```
