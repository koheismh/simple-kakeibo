# Implementation Plan: Budget Tracker

## Overview

個人向け家計簿Webアプリケーションの実装計画。バックエンド（Python Lambda）→ フロントエンド（バニラJS SPA）→ テスト→ 結合の順で段階的に実装する。NPMは使用せず、Pythonエコシステム（pytest + hypothesis + moto）でテスト環境を構築する。

## Tasks

- [ ] 1. プロジェクト構造とドキュメント整備
  - [ ] 1.1 ディレクトリ構造と設定ファイルを作成する
    - `frontend/`, `frontend/css/`, `frontend/js/`, `backend/handlers/`, `backend/lib/`, `tests/` ディレクトリを作成
    - `requirements.txt`（開発用: pytest, hypothesis, moto, boto3）を作成
    - `backend/requirements.txt`（本番用: boto3）を作成
    - `pytest.ini` にテスト設定（testpaths, markers）を記述
    - _Requirements: 8.9, 9.6_

  - [ ] 1.2 README.md を作成する
    - プロジェクト概要、技術スタック、ディレクトリ構成、セットアップ手順を記載
    - `pip install --target ./lib` による依存関係インストール方法を記載
    - テスト実行コマンド（`python -m pytest tests/ -v`）を記載
    - デプロイ方法（Lambda zipパッケージ）を記載
    - _Requirements: 全体_

  - [ ] 1.3 AGENT.md を作成する
    - Codex向けの開発ガイドラインを記載
    - 環境制約（NPM不使用、pip install --target、Python 3.12）を明記
    - コーディング規約、テスト方針、ファイル命名規則を記載
    - _Requirements: 全体_

- [ ] 2. バックエンド データモデルとバリデーション
  - [ ] 2.1 models.py を実装する
    - `backend/lib/models.py` に Transaction, Category, Categories, Settings データクラスを実装
    - `to_dict()`, `from_dict()`, `to_json()`, `from_json()` メソッドを実装
    - _Requirements: 9.1, 9.2, 9.3, 9.4_

  - [ ]* 2.2 Property 1: Transaction JSONラウンドトリップテストを実装する
    - **Property 1: Transaction JSONラウンドトリップ**
    - hypothesis で有効なTransactionオブジェクトを生成し、`to_json()` → `from_json()` のラウンドトリップ一致を検証
    - `@settings(max_examples=100)` を使用
    - **Validates: Requirements 9.4**

  - [ ]* 2.3 Property 2: Categories JSONラウンドトリップテストを実装する
    - **Property 2: Categories JSONラウンドトリップ**
    - hypothesis で有効なCategoriesオブジェクトを生成し、シリアライズ→デシリアライズの一致を検証
    - `@settings(max_examples=100)` を使用
    - **Validates: Requirements 10.9**

  - [ ] 2.4 validator.py を実装する
    - `backend/lib/validator.py` に `validate_transaction()`, `validate_category()`, `_is_valid_date()` を実装
    - ValidationResult クラスを実装
    - _Requirements: 1.3, 1.5, 1.6, 1.9, 9.1, 9.5, 10.2, 10.3_

  - [ ]* 2.5 Property 3: Transactionバリデーション正確性テストを実装する
    - **Property 3: Transactionバリデーションの正確性**
    - hypothesis で有効/無効なTransaction入力を生成し、有効入力は受理・無効入力は拒否されることを検証
    - 拒否時に不正フィールドが特定されることを検証
    - `@settings(max_examples=100)` を使用
    - **Validates: Requirements 1.3, 1.5, 1.9, 9.1, 9.5**

  - [ ]* 2.6 Property 8: カテゴリ追加バリデーションテストを実装する
    - **Property 8: カテゴリ追加バリデーション**
    - hypothesis で有効/無効なカテゴリ名と既存カテゴリリストを生成し、追加可否を検証
    - `@settings(max_examples=100)` を使用
    - **Validates: Requirements 10.1, 10.2, 10.3**

- [ ] 3. チェックポイント - モデルとバリデーション
  - Ensure all tests pass, ask the user if questions arise.
  - テスト実行: `python -m pytest tests/ -v`

- [ ] 4. バックエンド Lambda ハンドラー
  - [ ] 4.1 transaction_handler.py を実装する
    - `backend/handlers/transaction_handler.py` に `lambda_handler`, `handle_get`, `handle_post` を実装
    - GET: `months` パラメータで月別S3ファイルから読み込み、レスポンス返却
    - POST: バリデーション → UUID生成 → 月別ファイルへ追記（ファイル未存在時は新規作成）
    - S3エラーハンドリング（NoSuchKey → 空配列、その他 → 500エラー）
    - _Requirements: 1.1, 8.1, 8.2, 8.5, 8.9, 8.10, 9.6, 9.7_

  - [ ] 4.2 category_handler.py を実装する
    - `backend/handlers/category_handler.py` に `lambda_handler`, `handle_get`, `handle_put` を実装
    - GET: S3からcategories.json読み込み（未存在時は初期カテゴリ返却）
    - PUT: バリデーション → S3に保存
    - _Requirements: 1.7, 8.7, 8.8, 10.1, 10.4, 10.7, 10.8_

  - [ ] 4.3 settings_handler.py を実装する
    - `backend/handlers/settings_handler.py` に `lambda_handler`, `handle_get`, `handle_put` を実装
    - GET: S3からsettings.json読み込み（未存在時はデフォルト設定返却）
    - PUT: 設定をS3に保存
    - _Requirements: 2.1, 2.2, 8.6_

  - [ ]* 4.4 Property 6: 月別ファイルルーティングテストを実装する
    - **Property 6: 月別ファイルルーティング**
    - hypothesis で有効なTransactionの日付を生成し、保存先ファイル名のYYYY-MM部分が日付と一致することを検証
    - `@settings(max_examples=100)` を使用
    - **Validates: Requirements 8.9, 9.7**

  - [ ]* 4.5 Lambda ハンドラーのユニットテストを実装する
    - `tests/test_handlers.py` に moto を使用したS3モックテストを記述
    - transaction_handler: 正常保存、読み込み、バリデーションエラー、S3エラーをテスト
    - category_handler: 取得、更新、初期カテゴリ返却をテスト
    - settings_handler: 取得、更新、デフォルト設定返却をテスト
    - _Requirements: 8.1, 8.2, 8.3, 8.4, 8.8, 9.6, 9.7_

- [ ] 5. チェックポイント - バックエンド完了
  - Ensure all tests pass, ask the user if questions arise.
  - テスト実行: `python -m pytest tests/ -v`

- [ ] 6. フロントエンド コアモジュール
  - [ ] 6.1 index.html と styles.css を実装する
    - `frontend/index.html` にSPA構造（タブナビゲーション、各画面コンテナ）を実装
    - `frontend/css/styles.css` にレスポンシブデザイン（モバイル: シングルカラム、PC: 2カラム）を実装
    - タップターゲット最小44x44px、コントラスト比4.5:1以上、フォントサイズ最小14px
    - Chart.js CDNリンクを含める
    - _Requirements: 7.1, 7.2, 7.3, 7.4, 7.5, 7.6, 7.7_

  - [ ] 6.2 api.js を実装する
    - `frontend/js/api.js` にAPI通信モジュールを実装
    - getTransactions, postTransaction, getCategories, putCategories, getSettings, putSettings
    - エラーハンドリング（ネットワークエラー、HTTPエラー）
    - _Requirements: 8.1, 8.2, 8.10_

  - [ ] 6.3 store.js を実装する
    - `frontend/js/store.js` に状態管理モジュールを実装
    - transactions, categories, settings, filters, isWriting, writeQueue を管理
    - 書き込み排他制御（isWritingフラグ + キュー）を実装
    - _Requirements: 8.11_

  - [ ] 6.4 validator.js を実装する
    - `frontend/js/validator.js` にフロントエンド入力バリデーションを実装
    - validateTransaction, validateCategory, validateDateRange 関数
    - _Requirements: 1.3, 1.5, 1.6, 1.9, 10.2, 10.3_

  - [ ] 6.5 formatter.js を実装する
    - `frontend/js/formatter.js` に表示フォーマット関数を実装
    - formatAmount（収入: +プレフィックス、支出: -プレフィックス）、formatDate、formatMonthLabel
    - _Requirements: 3.2, 3.3_

  - [ ]* 6.6 Property 7: 金額フォーマットプレフィックス正確性テストを実装する
    - **Property 7: 金額フォーマットのプレフィックス正確性**
    - hypothesis でPython側のformatter相当ロジックをテストし、income → "+"、expense → "-" プレフィックスを検証
    - `@settings(max_examples=100)` を使用
    - **Validates: Requirements 3.2**

- [ ] 7. フロントエンド 機能モジュール
  - [ ] 7.1 router.js を実装する
    - `frontend/js/router.js` にタブ切替（入力画面、一覧画面、分析画面、設定画面）を実装
    - _Requirements: 全体_

  - [ ] 7.2 transaction-form.js を実装する
    - `frontend/js/transaction-form.js` にTransaction登録フォームを実装
    - 種別切替でカテゴリ選択肢を切り替え、デフォルトカテゴリ適用
    - 日付デフォルト値（当日）、バリデーション、保存処理
    - 保存成功時トースト表示（3秒）、保存失敗時エラーバナー表示
    - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 1.7, 1.8, 1.9, 2.3, 2.4, 2.5, 2.6_

  - [ ] 7.3 transaction-list.js を実装する
    - `frontend/js/transaction-list.js` にTransaction一覧表示を実装
    - 色分け表示（収入: 緑、支出: 赤）、+/- プレフィックス、日付降順ソート
    - カテゴリアイコン表示（設定あり: アイコン、なし: +/-記号フォールバック）
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5, 3.6, 10.11, 10.12_

  - [ ] 7.4 filter.js を実装する
    - `frontend/js/filter.js` にフィルタリングエンジンを実装
    - 種別フィルタ、カテゴリフィルタ（OR条件）、期間フィルタ、AND結合
    - デフォルト期間: 当月、リセット機能、0件メッセージ表示
    - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 4.7, 4.8_

  - [ ]* 7.5 Property 4: フィルタリング結果正確性テストを実装する
    - **Property 4: フィルタリング結果の正確性**
    - hypothesis でTransactionリストとフィルタ条件を生成し、結果がすべての条件を満たすこと・条件を満たす全件が含まれることを検証
    - Python側にフィルタリングロジックを再実装してテスト
    - `@settings(max_examples=100)` を使用
    - **Validates: Requirements 4.1, 4.2, 4.3, 4.5**

  - [ ]* 7.6 Property 5: フィルタ結果日付降順ソートテストを実装する
    - **Property 5: フィルタ結果の日付降順ソート**
    - hypothesis でTransactionリストを生成し、フィルタリング後の結果が日付降順であることを検証
    - `@settings(max_examples=100)` を使用
    - **Validates: Requirements 3.4**

- [ ] 8. フロントエンド グラフと設定
  - [ ] 8.1 line-chart.js を実装する
    - `frontend/js/line-chart.js` にChart.jsを使用した折れ線グラフを実装
    - 3ライン（収入、支出、収支差）描画、収支ラインは太線＋塗りつぶし
    - 期間に応じて日別/月別表示を自動切替（2ヶ月以上 → 月別）
    - ツールチップ、データなしメッセージ、レスポンシブ対応
    - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.5, 5.6, 5.7, 5.8, 5.9, 5.10_

  - [ ] 8.2 bar-chart.js を実装する
    - `frontend/js/bar-chart.js` にChart.jsを使用した積み上げ棒グラフを実装
    - カテゴリ別色分け、凡例、ツールチップ
    - デフォルト表示期間: 当年1月〜12月、レスポンシブ対応
    - _Requirements: 6.1, 6.2, 6.3, 6.4, 6.5, 6.6, 6.7_

  - [ ] 8.3 settings.js を実装する
    - `frontend/js/settings.js` に設定画面を実装
    - デフォルトカテゴリ設定（収入用・支出用）
    - カテゴリ管理（追加・削除）UIとアイコン選択機能
    - 削除時の確認ダイアログ、最低1件チェック
    - _Requirements: 2.1, 2.2, 2.5, 10.1, 10.2, 10.3, 10.4, 10.5, 10.6, 10.7, 10.8, 10.10_

  - [ ]* 8.4 Property 9: カテゴリ削除反映テストを実装する
    - **Property 9: カテゴリ削除の反映**
    - hypothesis でカテゴリ一覧（2件以上）を生成し、1件削除後に削除対象が含まれず長さが1減少することを検証
    - `@settings(max_examples=100)` を使用
    - **Validates: Requirements 10.4**

  - [ ]* 8.5 Property 10: アイコン表示ロジックテストを実装する
    - **Property 10: アイコン表示ロジック**
    - hypothesis でアイコン有無のカテゴリを生成し、アイコン設定時はアイコンが表示文字列に含まれ、未設定時は+/-記号がフォールバックされることを検証
    - `@settings(max_examples=100)` を使用
    - **Validates: Requirements 10.11, 10.12**

- [ ] 9. チェックポイント - フロントエンド完了
  - Ensure all tests pass, ask the user if questions arise.
  - テスト実行: `python -m pytest tests/ -v`

- [ ] 10. 結合とデプロイ準備
  - [ ] 10.1 app.js を実装し全モジュールを結合する
    - `frontend/js/app.js` にエントリポイントを実装
    - 各モジュールの初期化、初期データ読み込み、イベントバインド
    - _Requirements: 8.2, 8.8_

  - [ ] 10.2 deploy.sh を作成する
    - Lambda zipパッケージ作成スクリプトを実装
    - 依存関係インストール、ハンドラー＋libのパッケージング
    - _Requirements: 全体_

  - [ ]* 10.3 統合テストを実装する
    - `tests/test_integration.py` に moto を使用したエンドツーエンドフローのテストを記述
    - Transaction保存 → 読み込みフローの一貫性テスト
    - カテゴリ更新 → Transaction登録のフローテスト
    - _Requirements: 8.1, 8.2, 8.7, 9.6, 9.7_

- [ ] 11. 最終チェックポイント
  - Ensure all tests pass, ask the user if questions arise.
  - テスト実行: `python -m pytest tests/ -v`

## Notes

- タスクに `*` が付いているものはオプション（テスト関連）で、スキップ可能
- 各タスクは特定の Requirements を参照しトレーサビリティを確保
- チェックポイントで段階的に品質を検証
- プロパティベーステスト（hypothesis）はCorrectnessProperties 1〜10に対応
- フロントエンドのテストはバックエンドPythonで同等ロジックを検証する方式
- NPMは使用しない。Python依存関係は `pip install --target ./lib` で管理
- テスト実行: `python -m pytest tests/ -v`
- Property 4, 5, 7, 9, 10 はフロントエンドロジックだが、Python側に同等のロジックを実装してテストする

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1.1", "1.2", "1.3"] },
    { "id": 1, "tasks": ["2.1", "2.4"] },
    { "id": 2, "tasks": ["2.2", "2.3", "2.5", "2.6"] },
    { "id": 3, "tasks": ["4.1", "4.2", "4.3"] },
    { "id": 4, "tasks": ["4.4", "4.5"] },
    { "id": 5, "tasks": ["6.1", "6.2", "6.3", "6.4", "6.5"] },
    { "id": 6, "tasks": ["6.6", "7.1", "7.2", "7.3", "7.4"] },
    { "id": 7, "tasks": ["7.5", "7.6"] },
    { "id": 8, "tasks": ["8.1", "8.2", "8.3"] },
    { "id": 9, "tasks": ["8.4", "8.5"] },
    { "id": 10, "tasks": ["10.1", "10.2"] },
    { "id": 11, "tasks": ["10.3"] }
  ]
}
```
