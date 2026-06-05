# Requirements Document

## Introduction

個人用の家計簿アプリケーション。バイトの給料と主な出費を管理し、お金の推移を視覚的に把握できるシングルユーザー向けWebアプリケーション。フロントエンドはS3静的サイトホスティング、バックエンドはAPI Gateway + Lambda、データストアはS3上のJSONファイルで構成される。収入と支出はデータモデルとしてはシンプルに+/-の違いだけで管理し、機能的には同じフローで処理する。

## Glossary

- **Budget_Tracker**: 家計簿アプリケーション全体のシステム
- **Transaction_Manager**: 収入および支出（Transaction）の登録・管理を担当するコンポーネント。収入と支出を統一的なフローで処理する
- **Filter_Engine**: Transaction データのフィルタリングを担当するコンポーネント
- **Chart_Renderer**: グラフ（折れ線グラフ・棒グラフ）の描画を担当するコンポーネント
- **Data_Store**: S3上のJSONファイルによるデータ永続化を担当するコンポーネント。Transaction データは月別ファイル（`transactions_YYYY-MM.json`）に分割して管理する
- **Transaction**: 収入（+）または支出（-）の1件のデータレコード。種別（income/expense）で区別するが、機能的には同一のフローで処理される
- **Category_Manager**: カテゴリの追加・削除を担当するコンポーネント。ユーザーが自由にカテゴリをカスタマイズできる機能を提供する
- **Category**: Transaction の分類。収入用（バイト代など）と支出用（食費、交通費など）の両方に適用される。ユーザーが自由に追加・削除可能。オプションでアイコン（絵文字または記号）を紐づけることができる
- **Category_Icon**: カテゴリに紐づけるオプションのアイコン。絵文字アイコン（💼🍙🚃🎮🛒📱など）と記号ベースアイコン（●■▲★など）から選択可能。未設定の場合は従来通り+/-記号で表示される
- **Default_Category**: ユーザーが設定可能なデフォルトカテゴリ。Transaction 登録時にカテゴリ選択欄の初期値として使用される
- **List_View**: Transaction 一覧表示画面。収入は緑色、支出は赤色で色分け表示される

## Requirements

### Requirement 1: Transaction の登録

**User Story:** バイトをしている学生として、収入や支出を統一的なフローで登録したい。シンプルな操作で家計の記録をつけるためである。

#### Acceptance Criteria

1. WHEN ユーザーがTransaction 情報（種別、金額、日付、カテゴリ、メモ）を入力して保存ボタンを押した時、THE Transaction_Manager SHALL 入力されたデータをTransaction として Data_Store に保存する。種別は "income"（収入/+）または "expense"（支出/-）のいずれかとする
2. WHEN Transaction 登録が成功した時、THE Budget_Tracker SHALL 登録完了メッセージを画面に3秒間表示する
3. IF 金額が未入力、0以下、または9,999,999円を超える場合、THEN THE Transaction_Manager SHALL 金額の有効範囲（1円〜9,999,999円）を示すバリデーションエラーメッセージを表示し、保存を実行しない
4. IF 日付が未入力の場合、THEN THE Transaction_Manager SHALL 当日の日付をデフォルト値として設定する
5. IF 日付が本日から1年以上前、または本日より未来の日付の場合、THEN THE Transaction_Manager SHALL バリデーションエラーメッセージを表示し、保存を実行しない
6. IF カテゴリが未選択の場合、THEN THE Transaction_Manager SHALL カテゴリ選択を促すバリデーションエラーメッセージを表示し、保存を実行しない
7. WHEN Transaction 登録画面を開いた時、THE Transaction_Manager SHALL 種別に応じてユーザーが管理するカテゴリ一覧から選択肢を表示する。初期状態では収入用カテゴリとしてバイト代、お小遣い、その他を、支出用カテゴリとして食費、交通費、娯楽費、日用品、通信費、その他を提供する
8. IF Data_Store への保存処理が失敗した場合、THEN THE Transaction_Manager SHALL 保存失敗を示すエラーメッセージを表示し、ユーザーが入力した内容を画面上に保持する
9. THE Transaction_Manager SHALL メモフィールドを任意入力とし、最大100文字までの入力を受け付ける

### Requirement 2: デフォルトカテゴリの設定

**User Story:** バイトをしている学生として、よく使うカテゴリをデフォルトとして設定したい。毎回カテゴリを選択する手間を省くためである。

#### Acceptance Criteria

1. THE Transaction_Manager SHALL 収入用と支出用それぞれに対して、1つのデフォルトカテゴリをユーザーが設定できる機能を提供する
2. WHEN ユーザーがデフォルトカテゴリを設定した時、THE Transaction_Manager SHALL 設定されたカテゴリを Data_Store に保存する
3. WHEN Transaction 登録画面を開いた時、THE Transaction_Manager SHALL 選択された種別に対応するデフォルトカテゴリが設定されている場合、カテゴリ選択欄の初期値としてデフォルトカテゴリを適用する
4. WHEN デフォルトカテゴリが設定されていない状態でTransaction 登録画面を開いた時、THE Transaction_Manager SHALL カテゴリ選択欄を未選択状態で表示する
5. THE Transaction_Manager SHALL デフォルトカテゴリとして、種別に応じたカテゴリ一覧の中から1つを選択可能とする
6. WHEN デフォルトカテゴリが適用された状態でも、THE Transaction_Manager SHALL ユーザーがカテゴリを別の値に変更できる操作を許可する

### Requirement 3: Transaction 一覧の色分け表示

**User Story:** バイトをしている学生として、一覧画面で収入と支出を視覚的に区別したい。お金の流れをひと目で把握するためである。

#### Acceptance Criteria

1. THE List_View SHALL 収入（income）のTransaction を緑色系の配色で表示し、支出（expense）のTransaction を赤色系の配色で表示する
2. THE List_View SHALL 収入の金額表示に「+」プレフィックスを付与し、支出の金額表示に「-」プレフィックスを付与する
3. THE List_View SHALL 色分けに加えて「+」「-」記号による区別を行い、色覚に依存しない識別手段を提供する
4. THE List_View SHALL Transaction を日付降順（新しい順）で一覧表示し、各Transaction の種別、日付、カテゴリ、金額、メモを表示する
5. THE List_View SHALL デフォルト表示期間を当月（当月1日から当月末日まで）とし、当月分のTransactionのみを一覧に表示する
6. WHEN ユーザーが開始日・終了日を指定して期間を変更した時、THE List_View SHALL 指定された期間内のTransactionを一覧に表示する

### Requirement 4: データのフィルタリング

**User Story:** バイトをしている学生として、登録済みのデータを柔軟にフィルタリングしたい。給料だけ、特定カテゴリの支出だけなど、目的に応じてデータを絞り込むためである。

#### Acceptance Criteria

1. WHEN ユーザーがトランザクション種別（収入/支出）でフィルタを適用した時、THE Filter_Engine SHALL 指定された種別のTransactionのみを一覧に日付降順で表示する
2. WHEN ユーザーがカテゴリでフィルタを適用した時、THE Filter_Engine SHALL 1つ以上の指定されたカテゴリに該当するTransactionのみを一覧に表示する（複数カテゴリ選択時はOR条件で結合する）
3. WHEN ユーザーが期間（開始日・終了日）でフィルタを適用した時、THE Filter_Engine SHALL 開始日および終了日を含む指定期間内のTransactionのみを一覧に表示する
4. THE Filter_Engine SHALL 期間フィルタのデフォルト値を当月（当月1日から当月末日まで）とし、画面表示時に当月の開始日・終了日をフィルタ初期値として設定する
5. WHEN 複数のフィルタ条件（種別・カテゴリ・期間）が同時に指定された時、THE Filter_Engine SHALL すべての条件をAND条件として組み合わせて結果を表示する
6. IF フィルタ条件に一致するTransactionが存在しない場合、THEN THE Filter_Engine SHALL 結果が0件である旨のメッセージを表示し、フィルタ条件の変更または解除を促す導線を提供する
7. WHEN ユーザーがフィルタの解除操作を行った時、THE Filter_Engine SHALL すべてのフィルタ条件をリセットし、期間フィルタを当月（デフォルト値）に戻して表示する
8. WHEN フィルタが適用された時、THE Filter_Engine SHALL 3秒以内にフィルタ結果を表示する

### Requirement 5: 金額推移の折れ線グラフ表示

**User Story:** バイトをしている学生として、お金の推移を折れ線グラフで確認したい。収支の傾向を視覚的に把握するためである。

#### Acceptance Criteria

1. THE Chart_Renderer SHALL デフォルト表示期間を当月（当月1日から当月末日まで）とし、当月内の日別収支推移を折れ線グラフとして描画する。X軸に日付、Y軸に金額を表示する
2. WHEN ユーザーが開始日・終了日を指定して表示期間を2ヶ月以上に変更した時、THE Chart_Renderer SHALL 表示を日別推移から月別推移に切り替え、月別の収支推移を折れ線グラフとして描画する
3. WHEN ユーザーが開始日・終了日を指定して表示期間を1ヶ月以内に変更した時、THE Chart_Renderer SHALL 指定期間内の日別収支推移を折れ線グラフとして描画する
4. THE Chart_Renderer SHALL 収入の推移、支出の推移、および収支（収入−支出）の推移を同一グラフ上に3本の折れ線として描画し、各線を識別するための凡例を表示する
5. THE Chart_Renderer SHALL 収支（収入−支出）ラインを太線・メインカラー・塗りつぶし（線の下の領域を半透明で塗りつぶす）で最も目立つように描画する
6. THE Chart_Renderer SHALL 収入ラインおよび支出ラインを細線・点線など控えめな表示で補助的に描画し、収支ラインの視認性を妨げない配色とする
7. WHEN スマートフォン（画面幅768px未満）で表示する時、THE Chart_Renderer SHALL グラフをビューポート幅に合わせて描画し、軸ラベルおよびデータポイントが重ならず判読可能な状態を維持する
8. WHEN グラフのデータポイントをタップまたはホバーした時、THE Chart_Renderer SHALL 該当日または該当月の日付/月名、収入額、支出額、および差額（収入−支出）をツールチップで表示する
9. IF 表示対象期間にデータが1件も存在しない場合、THEN THE Chart_Renderer SHALL グラフ領域にデータが存在しない旨のメッセージを表示する
10. IF 表示対象期間内に一部の日または月のデータが存在しない場合、THEN THE Chart_Renderer SHALL 該当日/月のデータポイントを0円として扱い、折れ線を途切れさせずに描画する

### Requirement 6: 月別支出の棒グラフ表示

**User Story:** バイトをしている学生として、支出の内訳や月別の出費を棒グラフで確認したい。出費が多いカテゴリや月を一目で特定するためである。

#### Acceptance Criteria

1. THE Chart_Renderer SHALL デフォルト表示期間を当年1月〜12月とし、月単位の支出合計をカテゴリ別に色分けした積み上げ棒グラフとして描画する。X軸に各月ラベル（例: 「1月」〜「12月」）、Y軸に金額（円単位）を表示する
2. WHEN ユーザーが開始日・終了日を指定して表示期間を変更した時、THE Chart_Renderer SHALL 指定期間に含まれる月の支出合計をカテゴリ別積み上げ棒グラフとして描画し、X軸に各月ラベル、Y軸に金額（円単位）を表示する
3. THE Chart_Renderer SHALL 棒グラフの各カテゴリの色分けに対応する凡例を表示する
4. WHILE ビューポート幅が768px未満である間、THE Chart_Renderer SHALL 棒グラフをビューポート幅の100%で描画し、横スクロールなしで全体が閲覧可能な状態を維持する
5. WHEN 棒グラフの棒をタップまたはホバーした時、THE Chart_Renderer SHALL 該当月のカテゴリ別支出内訳（カテゴリ名と金額）をツールチップで表示する
6. IF 表示対象期間に支出データが1件も存在しない場合、THEN THE Chart_Renderer SHALL グラフ領域にデータが存在しない旨のメッセージを表示する
7. IF 特定の月の支出合計が0円の場合、THEN THE Chart_Renderer SHALL 該当月をX軸に表示し、高さ0の棒として描画する

### Requirement 7: レスポンシブデザイン

**User Story:** バイトをしている学生として、スマートフォンでもPCでも快適に利用したい。外出先ではスマホで入力し、家ではPCで分析するためである。

#### Acceptance Criteria

1. WHILE 画面幅が320px以上768px未満の場合、THE Budget_Tracker SHALL モバイル向けのシングルカラムレイアウトで全機能を縦方向に配置して表示する
2. WHILE 画面幅が768px以上の場合、THE Budget_Tracker SHALL PC向けの2カラムレイアウト（ナビゲーション領域とメインコンテンツ領域）で表示し、max-width制限を設けず画面幅をフルに活用する
3. WHILE 画面幅が768px以上で分析画面を表示する場合、THE Chart_Renderer SHALL 折れ線グラフと棒グラフを横並び2カラムで配置して表示する
4. WHILE 画面幅が768px以上で設定画面を表示する場合、THE Budget_Tracker SHALL 設定項目をマルチカラムグリッドで配置して表示する
5. THE Budget_Tracker SHALL すべてのインタラクティブ要素（ボタン、リンク、入力フィールド）のタップターゲットを最小44x44ピクセルで提供する
6. THE Budget_Tracker SHALL 背景色と文字色のコントラスト比4.5:1以上を維持し、彩度の高いアクセントカラーを使用した配色を適用する
7. THE Budget_Tracker SHALL すべての画面幅において本文テキストを最小14px、見出しテキストを最小18pxのフォントサイズで表示する

### Requirement 8: データの永続化

**User Story:** バイトをしている学生として、登録したデータが消えずに保存されてほしい。過去のデータを振り返るためである。

#### Acceptance Criteria

1. WHEN Transaction が登録された時、THE Data_Store SHALL Transaction データをJSON形式でS3バケットに5秒以内に保存し、保存完了をユーザーに通知する
2. WHEN Budget_Tracker が起動した時、THE Data_Store SHALL S3バケットから当月分のTransaction データファイルを読み込み、画面に表示可能な状態にする
3. IF S3への保存が失敗した場合、THEN THE Data_Store SHALL 保存失敗を示すエラーメッセージをユーザーに表示し、入力済みデータを画面上に保持したまま、ユーザーが手動で再保存を実行できる手段を提供する
4. IF S3からのデータ読み込みが失敗した場合、THEN THE Data_Store SHALL 読み込み失敗を示すエラーメッセージをユーザーに表示し、ユーザーが手動で再読み込みを実行できる手段を提供する
5. THE Data_Store SHALL 各Transaction データに対してUUID形式の一意のIDを付与し、重複なく識別可能にする
6. THE Data_Store SHALL デフォルトカテゴリ設定をJSON形式でS3バケットに保存し、アプリ起動時に読み込む
7. THE Data_Store SHALL カテゴリ一覧データ（収入用・支出用それぞれ）をJSON形式でS3バケットに保存し、アプリ起動時に読み込む
8. WHEN Budget_Tracker が起動した時、THE Data_Store SHALL S3バケットからカテゴリ一覧データを読み込み、カテゴリデータが存在しない場合は初期カテゴリ（収入用: バイト代、お小遣い、その他 / 支出用: 食費、交通費、娯楽費、日用品、通信費、その他）を設定する
9. THE Data_Store SHALL Transaction データを月別にJSONファイルとして分割し、ファイル命名規則は `transactions_YYYY-MM.json`（例: `transactions_2024-06.json`）とする。想定データ量は1日あたり約10件、月あたり約300件とする
10. WHEN フィルタリングまたは画面表示で特定期間のデータが必要になった時、THE Data_Store SHALL 該当する月のJSONファイルのみをS3バケットからオンデマンドで読み込み、不要な月のファイルは読み込まない
11. WHEN Transaction データの書き込みが要求された時、THE Data_Store SHALL フロントエンドで書き込み中フラグによる簡易的な排他制御を行い、書き込み処理中に別の書き込み要求が発生した場合は先行する処理の完了を待ってから後続の処理を実行する

### Requirement 9: Transaction データの構造

**User Story:** 開発者として、Transactionデータの構造が明確に定義されていてほしい。将来の機能拡張やCodexによるCI開発を容易にするためである。

#### Acceptance Criteria

1. THE Data_Store SHALL 各Transaction に対して、以下のフィールドを保持する: ID（UUIDv4形式の文字列）、種別（"income" または "expense" のいずれか）、金額（正の整数）、日付（ISO 8601形式の文字列）、カテゴリ（1文字以上50文字以下の文字列）、メモ（0文字以上100文字以下の文字列）。ID・種別・金額・日付・カテゴリは必須とし、メモは空文字列を許容する
2. THE Data_Store SHALL 金額を1以上9,999,999以下の整数（円単位）として保存する。収入・支出の区別は種別フィールドで表現し、金額フィールドは常に正の値とする
3. THE Data_Store SHALL 日付をISO 8601形式（YYYY-MM-DD）で保存する
4. THE Data_Store SHALL 有効なTransaction オブジェクトをJSON形式にシリアライズした後にデシリアライズした結果が、元のTransaction オブジェクトと全フィールドにおいて等価であることを保証する（ラウンドトリッププロパティ）
5. IF Transaction オブジェクトの必須フィールドが欠落している、または各フィールドが定義された形式・範囲に適合しない場合、THEN THE Data_Store SHALL 当該Transaction を無効として拒否し、どのフィールドが不正であるかを示すエラーメッセージを返す
6. THE Data_Store SHALL 月別ファイル（`transactions_YYYY-MM.json`）内のデータ構造を、Transaction オブジェクトの配列として保持する。ファイルのルート要素は `{"transactions": [...]}` 形式のオブジェクトとする
7. WHEN 新規Transaction を保存する時、THE Data_Store SHALL Transaction の日付フィールドから対象月を判定し、該当する月別ファイルにTransaction を追記する。該当月のファイルが存在しない場合は新規作成する

### Requirement 10: カテゴリの管理

**User Story:** バイトをしている学生として、カテゴリを自由に追加・削除したい。自分の生活に合った分類でお金を管理するためである。

#### Acceptance Criteria

1. WHEN ユーザーが新しいカテゴリ名と種別（収入用/支出用）を指定して追加操作を行った時、THE Category_Manager SHALL 指定された種別のカテゴリ一覧に新しいカテゴリを追加し、Data_Store に保存する
2. IF 追加しようとしたカテゴリ名が同一種別の既存カテゴリと重複する場合、THEN THE Category_Manager SHALL 重複を示すエラーメッセージを表示し、追加を実行しない
3. IF カテゴリ名が空文字列、または50文字を超える場合、THEN THE Category_Manager SHALL カテゴリ名の有効範囲（1文字〜50文字）を示すバリデーションエラーメッセージを表示し、追加を実行しない
4. WHEN ユーザーがカテゴリの削除操作を行った時、THE Category_Manager SHALL 指定されたカテゴリをカテゴリ一覧から削除し、Data_Store に保存する
5. IF 削除対象のカテゴリが既存のTransaction で使用されている場合、THEN THE Category_Manager SHALL 使用中である旨の確認メッセージを表示し、ユーザーが削除を確定した場合のみ削除を実行する。削除されたカテゴリを持つ既存Transaction のカテゴリ値は変更せずそのまま保持する
6. IF カテゴリ一覧が0件になる削除操作が行われた場合、THEN THE Category_Manager SHALL 最低1つのカテゴリが必要である旨のエラーメッセージを表示し、削除を実行しない
7. THE Category_Manager SHALL すべてのカテゴリ（初期カテゴリを含む）を削除可能とする
8. WHEN カテゴリが追加または削除された時、THE Category_Manager SHALL Transaction 登録画面のカテゴリ選択肢に変更を即座に反映する
9. THE Category_Manager SHALL カテゴリ一覧データをJSON形式にシリアライズした後にデシリアライズした結果が、元のカテゴリ一覧と等価であることを保証する（ラウンドトリッププロパティ）
10. WHEN ユーザーがカテゴリを追加する時、THE Category_Manager SHALL カテゴリ名に加えてオプションでアイコン（絵文字または記号）を選択できるUIを提供する。絵文字アイコン（💼🍙🚃🎮🛒📱など）と記号ベースアイコン（●■▲★など）を選択肢として用意する
11. THE List_View SHALL カテゴリにアイコンが設定されている場合、一覧表示でカテゴリ名の横にアイコンを表示する
12. IF カテゴリにアイコンが設定されていない場合、THEN THE List_View SHALL 従来通り+/-記号による表示を行う
