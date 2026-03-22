# 入居時損傷レポート作成 Webアプリ仕様書

## 概要

Google Drive の共有フォルダに保存されている入居時の写真・動画を読み込み、各ファイルに対して音声入力で損傷内容を記録し、最終的に **PDF** と **Excel** 形式のレポートを出力する Web アプリを構築する。

本アプリは、賃貸物件の入居直後に実施する現況確認を効率化することを目的とし、以下のような項目を整理できるようにする。

- 汚れ
- キズ
- ひび / 割れ / 欠け
- 塗装の粗さ / 塗りムラ
- 釘 / フック / 粘着物など壁を傷つけうる残置物
- 現在は使われていない穴
- その他の気になる劣化や不具合

---

## ゴール

ユーザーが Google Drive の共有リンクを入力し、Drive フォルダ内の画像・動画を順番に確認しながら音声で内容を登録し、最終的に以下をダウンロードできること。

1. **PDF レポート**
2. **Excel レポート（画像埋め込み付き）**

---

## 対応対象

- 公開設定が **「リンクを知っている全員が閲覧可能」** の Google Drive フォルダ
- フォルダ構成は次の 2 パターンに対応

### パターンA: エリアごとにサブフォルダ分けされている
例:
- Entrance/
- Living Room/
- Bedroom/
- Bathroom/

この場合、各ファイルの **Area** はサブフォルダ名から自動セットする。

### パターンB: フォルダ分けされていない
例:
- IMG_001.jpg
- IMG_002.jpg
- VID_003.mov

この場合、各ファイルごとにユーザーが **Area** を入力する。

---

## 前提と注意

- Google Drive の通常の共有リンクは、そのままではファイル一覧やサムネイル取得が安定しない場合があるため、実装では **Google Drive API + 公開ファイル取得戦略** を基本とする。
- 可能であれば、バックエンドで Google Drive API を用いてフォルダ内容を取得する。
- 完全匿名での Drive 内容取得が難しいケースに備え、将来的に以下の代替案も入れやすい構成にする。
  - Google OAuth ログインで本人の Drive にアクセス
  - 共有フォルダを ZIP / 画像一括アップロードで代替

---

# 1. ユーザーフロー

## Step 1: 初期設定

ユーザー入力項目:
- Google Drive フォルダ共有リンク
- フォルダ構成の選択
  - `エリアごとにサブフォルダ分けされている`
  - `フォルダ分けされていない`

実行内容:
- Drive フォルダを解析
- 対象ファイル一覧を取得
- 画像と動画を抽出
- サブフォルダ型の場合は Area 候補を自動で取得

### バリデーション
- リンク形式が Google Drive フォルダ URL か
- 共有アクセス可能か
- ファイルが 1 件以上存在するか
- 対応拡張子か

対応拡張子例:
- 画像: jpg, jpeg, png, webp, heic（可能なら変換）
- 動画: mp4, mov, m4v, webm

---

## Step 2: ファイル確認・音声入力

Drive 内の画像・動画を 1 件ずつ表示する。

### 表示内容
- 現在のファイルのプレビュー
- ファイル名
- 現在の進捗（例: 12 / 68）
- 所属エリア（自動 or 入力）
- Drive への元リンク
- 再生可能な動画プレビュー（動画の場合）

### 入力項目

#### サブフォルダ分けされている場合
1. Damage Type
2. Detailed Location
3. Notes（任意テキスト or 音声）

#### サブフォルダ分けされていない場合
1. Area
2. Damage Type
3. Detailed Location
4. Notes（任意テキスト or 音声）

※ 要件上は 2 項目 / 3 項目が主ですが、JSON に `Notes` があるため UI 上は任意項目として持たせる。

---

## Step 3: 音声入力の流れ

各ファイルについて、以下の順番で音声入力できるようにする。

### サブフォルダ分けあり
1. **Damage Type** を音声入力
2. 自動整形
3. 直後に自動で **Detailed Location** の音声入力開始
4. 必要なら **Notes** を任意入力
5. 必須項目が埋まったら `Next` 表示

### サブフォルダ分けなし
1. **Area** を音声入力
2. 自動整形
3. 直後に自動で **Damage Type** の音声入力開始
4. 自動整形
5. 直後に自動で **Detailed Location** の音声入力開始
6. 必要なら **Notes** を任意入力
7. 必須項目が埋まったら `Next` 表示

### 音声入力 UX 要件
- 音声入力完了直後、**次の入力欄が自動で録音待機状態** になる
- 音声入力ボタンだけでなく、手入力にも切り替え可能にする
- 認識中 / 完了 / エラー / 再試行可能 の状態を明示する
- 録音完了後に内容を編集可能
- 誤認識時に再録音できる
- 日本語・英語・中国語など、入力言語が何であっても最終表示は **統一表現** に正規化する

---

## Step 4: 出力

すべてのファイルに対する入力が終わったら、以下を生成する。

### 出力物
1. PDF レポート
2. Excel レポート

### 追加要件
- 画像は PDF / Excel に **実際の画像を埋め込む**
- 動画は冒頭約 2 秒時点のフレームをキャプチャし、画像として埋め込む
- 各行 / 各項目から元 Drive ファイルリンクを参照可能にする
- レポート内に **元の Drive フォルダリンク** も明記する

---

# 2. データモデル

## レコード構造

```json
{
  "Area": "Living Room",
  "File Name": "IMG_1024.jpg",
  "Drive Link": "https://drive.google.com/...",
  "Image": "embedded image or thumbnail",
  "File Type": "image",
  "Damage Type": "Wall stain near lower right corner",
  "Detailed Location": "Living room, TV wall, lower-right side near skirting",
  "Notes": "Faint gray stain; likely pre-existing"
}
```

## 内部型定義案

```ts
export type MediaType = 'image' | 'video'

export interface MediaItem {
  id: string
  name: string
  mimeType: string
  type: MediaType
  areaFromFolder?: string
  driveFileId?: string
  driveLink: string
  thumbnailUrl?: string
  previewUrl?: string
  extractedFrameUrl?: string
  folderPath?: string
  order: number
}

export interface InspectionRecord {
  mediaId: string
  area: string
  fileName: string
  driveLink: string
  imageDataUrl?: string
  fileType: MediaType
  damageType: string
  detailedLocation: string
  notes: string
}

export interface SessionConfig {
  driveFolderUrl: string
  structureType: 'grouped-by-area' | 'ungrouped'
  folderName?: string
  totalFiles: number
}
```

---

# 3. 音声入力の正規化仕様

## 目的
音声入力結果は表記ゆれが出やすいため、レポートには **一貫した・明確な・対外説明に耐える表現** を保存する。

## 基本方針
- 音声認識結果は一旦 raw テキストとして保持
- 保存時に整形済みテキストへ変換
- UI 上では raw と normalized を必要に応じて見比べられるようにしてもよい

## Damage Type 正規化ルール

自由入力をそのまま使うのではなく、次のような統一カテゴリ + 補足表現を推奨する。

### 推奨カテゴリ例
- Scratch
- Stain
- Crack
- Paint unevenness
- Hole
- Remaining hook
- Remaining nail
- Adhesive residue
- Dent
- Chip
- Rust
- Mold
- Other

### 正規化例
- 「壁にちょっと黒い汚れ」
  → `Stain on wall`
- 「フックが残ってる」
  → `Remaining hook on wall`
- 「塗装が雑」
  → `Paint unevenness`
- 「小さい穴が空いてる」
  → `Small hole on wall`
- 「床のひび」
  → `Crack on floor`

## Detailed Location 正規化ルール

曖昧な表現を避け、**Area + 対象 + 位置関係** の順で整理する。

### フォーマット例
`[Area], [surface/object], [relative position]`

例:
- `Living room, wall, lower-right side`
- `Entrance, floor tile, near door threshold`
- `Bedroom, closet inner wall, upper-left corner`
- `Bathroom, sink cabinet, below basin`

## Notes
- 任意入力
- 目視補足や程度感、原因推定、サイズ感を記載
- 例:
  - `Approx. 3 cm scratch`
  - `Looks pre-existing`
  - `Old unused hole`

---

# 4. UI/UX 仕様

## 画面一覧

### 4.1 Setup Page
役割:
- Drive リンク入力
- フォルダ構成選択
- 読み込み開始

表示要素:
- タイトル
- 説明文
- URL 入力欄
- 構成選択ラジオボタン
- 解析開始ボタン
- バリデーションエラー表示

### 4.2 Review Page
役割:
- 各画像 / 動画の確認
- 音声入力と内容編集

表示要素:
- 左: メディアプレビュー
- 右: 入力フォーム
- 上部: 進捗バー
- 下部: Back / Save Draft / Next

#### 入力コンポーネント
- Area フィールド（必要時のみ）
- Damage Type フィールド
- Detailed Location フィールド
- Notes フィールド
- 各欄にマイクボタン
- 音声ステータス表示
- 認識テキストプレビュー
- 正規化後プレビュー

### 4.3 Completion Page
役割:
- 出力ダウンロード
- 一覧プレビュー

表示要素:
- 完了メッセージ
- 件数サマリ
- PDF ダウンロード
- Excel ダウンロード
- JSON / CSV エクスポート（任意）
- 参照 Drive フォルダリンク

---

# 5. 動画対応仕様

## 要件
動画ファイルに対しては、レポートに動画そのものではなく **キャプチャ画像** を埋め込む。

## 実装方針
- ブラウザまたはサーバーで動画を読み込む
- 2 秒地点のフレームを取得
- 2 秒未満の動画なら 0.5 秒〜1 秒地点など安全な位置を使う
- canvas に描画して PNG/JPEG を生成
- PDF / Excel にその画像を埋め込む

## 備考
- ブラウザだけで安定しない動画形式がある場合はバックエンド変換に逃がす
- mov / heic など互換性に注意

---

# 6. PDF 出力仕様

## レイアウト案

### 6.1 表紙
- タイトル: `Move-in Condition Report`
- 作成日時
- 対象 Drive フォルダリンク
- 総件数

### 6.2 サマリページ
- エリア別件数
- Damage Type 別件数

### 6.3 詳細ページ
各ファイルごとに以下を表示:
- 画像 / 動画キャプチャ
- Area
- File Name
- File Type
- Damage Type
- Detailed Location
- Notes
- Drive Link

## レイアウト要件
- 1 ページに 1〜2 件
- 画像は十分見やすいサイズ
- 長文は折り返し
- 印刷時に崩れにくい構成

---

# 7. Excel 出力仕様

## シート構成

### Sheet 1: Summary
列例:
- Area
- Count
- Damage Type Breakdown

### Sheet 2: Detailed Report
列:
- Area
- File Name
- Drive Link
- Image
- File Type
- Damage Type
- Detailed Location
- Notes

## 要件
- `Image` 列には実際の画像をセル付近に埋め込む
- 行の高さを自動調整または十分大きくする
- Drive Link はクリック可能なハイパーリンクにする
- 先頭行固定
- フィルタ有効

---

# 8. 推奨技術構成

## フロントエンド
- React
- TypeScript
- Next.js App Router
- Tailwind CSS
- Zustand または React Context
- React Hook Form
- Zod

## 音声入力
候補:
- Web Speech API（簡易版・ブラウザ依存あり）
- OpenAI Whisper API（推奨）

推奨:
- 最初は Web Speech API で素早くプロトタイプ
- 実運用は Whisper API で精度と多言語対応を強化

## バックエンド
- Next.js Route Handlers または Node/Express

## Drive 取得
候補:
- Google Drive API
- 公開リンク解析の補助ロジック

## PDF 生成
候補:
- pdf-lib
- @react-pdf/renderer
- Puppeteer HTML→PDF

推奨:
- 見た目重視なら HTML テンプレート + Puppeteer

## Excel 生成
- ExcelJS

## 動画フレーム抽出
候補:
- ブラウザの video + canvas
- ffmpeg.wasm
- サーバー側 ffmpeg

推奨:
- まずはブラウザで抽出
- 不安定な形式はサーバー ffmpeg にフォールバック

---

# 9. API / 処理分割案

## API 1: Drive フォルダ解析
`POST /api/drive/parse`

入力:
```json
{
  "driveFolderUrl": "https://drive.google.com/drive/folders/...",
  "structureType": "grouped-by-area"
}
```

出力:
```json
{
  "folderName": "Photo Evidences for moving in",
  "folderLink": "https://drive.google.com/drive/folders/...",
  "items": [
    {
      "id": "file-1",
      "name": "IMG_001.jpg",
      "type": "image",
      "mimeType": "image/jpeg",
      "driveLink": "https://drive.google.com/file/d/.../view",
      "previewUrl": "...",
      "areaFromFolder": "Living Room",
      "order": 1
    }
  ]
}
```

## API 2: 音声文字起こし
`POST /api/transcribe`

- 音声 blob を受け取る
- テキストへ変換
- 必要なら言語判定

## API 3: 正規化
`POST /api/normalize`

入力:
```json
{
  "field": "damageType",
  "text": "壁に黒い汚れがあります",
  "area": "Living Room"
}
```

出力:
```json
{
  "normalized": "Stain on wall"
}
```

## API 4: レポート生成
`POST /api/report/generate`

入力:
- セッション情報
- 全 InspectionRecord
- 画像 / 動画キャプチャデータ

出力:
- PDF バイナリ URL
- Excel バイナリ URL

---

# 10. 正規化ロジックの実装方針

## 10.1 ルールベース + LLM 併用

### Damage Type
1. 既知語彙にマッピング
2. 類義語を統一
3. 必要に応じて LLM で短く明確な表現へ変換

### 例
- キズ / scratch / 擦れ → `Scratch`
- シミ / 汚れ / stain → `Stain`
- 穴 / hole / ビス穴 → `Hole`
- フック / hook が残存 → `Remaining hook`
- 釘 / nail が残存 → `Remaining nail`

## 10.2 Detailed Location 整形
自由入力を以下のように整形:
- 面や対象を補う
- 位置表現を補う
- 長すぎる場合は要約

---

# 11. 保存・再開仕様

## 要件
- 長い作業になる可能性があるため、途中保存が必要

## 実装案
- LocalStorage に自動保存
- サーバー保存も将来追加可能

保存対象:
- SessionConfig
- MediaItems
- InspectionRecords
- 現在インデックス

復元時:
- 前回の続きから再開できる

---

# 12. エラーハンドリング

## 想定エラー
- Drive リンクが無効
- 公開設定不足でアクセス不可
- 対応外ファイル形式
- 動画サムネイル抽出失敗
- 音声認識失敗
- PDF / Excel 生成失敗

## UI 要件
- エラー理由を具体的に表示
- 再試行導線を用意
- スキップ可能にするかはオプションで検討

---

# 13. セキュリティ・運用観点

- 公開リンク経由の情報取得は最小限にする
- ユーザーの Drive ファイルを永続保存しない
- レポート生成後、サーバー上の一時ファイルは削除する
- 音声データも必要以上に保持しない
- API キーはサーバー側でのみ扱う

---

# 14. MVP 範囲

## 必須
- Drive リンク入力
- フォルダ構成選択
- 画像 / 動画一覧取得
- 1 件ずつレビュー
- 音声入力
- 項目正規化
- PDF / Excel 出力
- 動画の 2 秒キャプチャ
- ローカル保存

## 後回し可
- OCR による自動損傷候補抽出
- 画像比較 / 類似写真検出
- Damage Type のタグ提案
- 多人数共同レビュー
- Google OAuth ログイン
- クラウド保存
- 英日併記レポート

---

# 15. Antigravity 実装指示

以下を Antigravity に渡して、段階的に実装を進める。

## 実装方針
- Next.js + TypeScript + Tailwind で構築
- App Router を使用
- UI はシンプルかつ業務向けで、PC で使いやすいレイアウト
- 画像確認を優先し、1画面で入力しやすくする
- 音声入力はまず Web Speech API で実装し、後で Whisper に差し替えやすい抽象化を入れる
- Excel は ExcelJS、PDF は HTML + Puppeteer で生成
- 動画サムネイルはまずブラウザ抽出、失敗時はバックエンド fallback を想定した設計

## Antigravity への依頼内容

### Phase 1: セットアップと基本画面
1. Next.js プロジェクトを作成
2. Setup Page を作成
3. Google Drive フォルダリンク入力 UI を実装
4. `grouped-by-area` / `ungrouped` の選択 UI を実装
5. バリデーションを追加
6. ダミーデータで Review Page へ遷移できるようにする

### Phase 2: Drive 解析
1. Google Drive フォルダ URL からフォルダ ID を抽出する utility を作成
2. Drive API または代替取得ロジックでファイル一覧を取得する API を作成
3. サブフォルダあり / なしの両パターンで MediaItem 一覧を返す
4. 画像と動画だけを抽出する
5. 各ファイルの preview URL / driveLink / fileType を生成する

### Phase 3: Review UI
1. 左にメディアプレビュー、右に入力フォームの 2 カラム UI を作成
2. 進捗表示を追加
3. grouped-by-area の場合は Area を読み取り専用表示
4. ungrouped の場合は Area 入力欄を表示
5. Damage Type / Detailed Location / Notes フィールドを実装
6. 必須項目が揃うまで Next を非表示または disabled にする
7. Back / Next / Save Draft を実装

### Phase 4: 音声入力
1. 音声入力 hook を作成
2. 各フィールドごとに録音開始 / 停止 / 再試行可能にする
3. 1 フィールド完了後、自動で次の対象フィールドの録音待機に移る
4. 認識結果を手修正できるようにする
5. 音声認識が失敗した場合は手入力へ自然に切り替えられるようにする

### Phase 5: 正規化
1. Damage Type の候補辞書を作成
2. ルールベースで表記ゆれを統一
3. Detailed Location を `[Area], [surface/object], [relative position]` に近い形へ整形
4. Notes は自由入力で保持
5. 正規化前後を比較できる内部設計にする

### Phase 6: 動画サムネイル
1. 動画ファイルの 2 秒時点キャプチャを生成する utility を作成
2. 動画が短い場合の fallback を実装
3. 抽出画像を data URL or blob として保持する
4. レポート出力に渡せるようにする

### Phase 7: レポート生成
1. JSON 配列を InspectionRecord から構築
2. ExcelJS で Detailed Report シートを生成
3. 画像列に画像を埋め込む
4. Summary シートを追加
5. HTML テンプレートから PDF を生成
6. PDF に画像、表、Drive フォルダリンクを含める
7. ダウンロードボタンを Completion Page に実装

### Phase 8: 保存と品質向上
1. LocalStorage 自動保存
2. ページ再読込後の復元
3. エラーハンドリング強化
4. ローディング状態の改善
5. 大量ファイル時のパフォーマンス改善

---

# 16. コンポーネント設計案

```ts
components/
  setup/
    DriveLinkForm.tsx
    StructureTypeSelector.tsx
  review/
    MediaPreview.tsx
    ProgressHeader.tsx
    InspectionForm.tsx
    VoiceInputButton.tsx
    NormalizedPreview.tsx
    NavigationControls.tsx
  completion/
    DownloadPanel.tsx
    SummaryCard.tsx

lib/
  drive/
    extractFolderId.ts
    parseDriveFolder.ts
  speech/
    useSpeechInput.ts
  normalize/
    normalizeDamageType.ts
    normalizeLocation.ts
  media/
    extractVideoFrame.ts
  report/
    buildReportRows.ts
    generateExcel.ts
    generatePdf.ts
  storage/
    saveSession.ts
    restoreSession.ts
```

---

# 17. 画面文言例

## Setup Page
- Title: `Move-in Condition Report Builder`
- Description: `Paste a public Google Drive folder link and review each image/video to generate a structured move-in report.`
- Button: `Load Folder`

## Review Page
- Section Title: `Review Evidence`
- Field Label: `Area`
- Field Label: `Damage Type`
- Field Label: `Detailed Location`
- Field Label: `Notes`
- Button: `Start Voice Input`
- Button: `Next`
- Button: `Back`
- Button: `Save Draft`

## Completion Page
- Title: `Report Ready`
- Button: `Download PDF`
- Button: `Download Excel`
- Link Label: `Open Original Drive Folder`

---

# 18. 受け入れ条件

以下を満たしたら MVP 完了とする。

1. 公開 Google Drive フォルダリンクを入力できる
2. grouped / ungrouped を選択できる
3. フォルダ内の画像・動画を順番に表示できる
4. grouped では 2 必須項目、ungrouped では 3 必須項目を入力できる
5. 音声入力後、自動で次フィールドへ進む
6. 入力内容が正規化される
7. 全件完了後、PDF と Excel を出力できる
8. Excel に画像が埋め込まれている
9. 動画は 2 秒時点キャプチャが埋め込まれている
10. PDF / Excel の両方に元 Drive フォルダリンクが含まれる

---

# 19. 実装時の補足メモ

- Google Drive の共有リンクだけで全階層を安定取得する部分は最難所なので、ここは最初にスパイク実装する
- もし公開リンクのみで一覧取得が不安定なら、すぐに代替導線を用意する
  - Google ログイン
  - ファイル一括アップロード
  - CSV/JSON インポート
- ただし UI/レビュー体験とレポート出力部分は Drive 取得方法と疎結合にしておく

---

# 20. Antigravity にそのまま渡す短縮プロンプト

```md
Google Drive の公開共有フォルダにある入居時写真・動画をレビューして、損傷レポートを PDF / Excel に出力する Web アプリを Next.js + TypeScript + Tailwind で作ってください。

要件:
- 初期画面で Google Drive フォルダ共有リンクを入力
- フォルダ構成が `grouped-by-area` か `ungrouped` か選択
- grouped-by-area の場合、サブフォルダ名を Area として自動使用
- ungrouped の場合、各ファイルごとに Area を入力
- 画像 / 動画を 1 件ずつ表示
- grouped-by-area の場合の必須入力は `Damage Type`, `Detailed Location`
- ungrouped の場合の必須入力は `Area`, `Damage Type`, `Detailed Location`
- `Notes` は任意入力
- 各フィールドは音声入力可能
- 1項目入力後に次の項目の音声入力が自動開始される UX にする
- 音声認識結果は正規化し、表記ゆれの少ない明確な文章で保存
- 全件完了後、以下の JSON 形式で出力元データを構築する

{
  "Area": area_name,
  "File Name": file,
  "Drive Link": "",
  "Image": "",
  "File Type": file_type,
  "Damage Type": damage_type,
  "Detailed Location": "",
  "Notes": ""
}

- Excel には実際の画像を埋め込む
- 動画は開始 2 秒付近のフレームをキャプチャして画像として埋め込む
- PDF にも画像を埋め込む
- PDF / Excel ともに元 Drive フォルダリンクを含める
- LocalStorage で途中保存・再開可能にする

実装はフェーズ分けして、まずは動く MVP を優先してください。
```
