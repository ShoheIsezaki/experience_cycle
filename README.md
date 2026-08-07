# 経験学習サイクル (experience_cycle)

デービッド・コルブの **経験学習モデル** を毎日記録するための、シンプルなPWA（プログレッシブ・ウェブアプリ）です。iPhone の Safari で開き、ホーム画面に追加してアプリのように使えます。データは既定では端末内（IndexedDB）にのみ保存されます。任意で **Google ログインによるクラウド同期（Supabase）** を設定すると、複数端末・複数ブラウザ間で記録を同期できます（未設定なら従来どおりローカルのみで全機能が動作します）。

公開URL: https://shoheisezaki.github.io/experience_cycle/

## 経験学習サイクルとは

コルブの経験学習モデルは、経験を確かな学びに変えるための4ステップの循環プロセスです。

1. **🌱 具体的経験 (Concrete Experience)** — 実際に行動し、経験する
2. **🔍 内省的観察 (Reflective Observation)** — その経験を振り返る
3. **💡 抽象的概念化 (Abstract Conceptualization)** — 教訓・法則として概念化する
4. **🚀 能動的実験 (Active Experimentation)** — 次の場面で試す

このアプリでは、1日1レコードで上記4項目と「今日の学習状態」を表す天気マーク（☀️🌤☁️🌧⛈）を記録できます。すべての項目は任意入力で、天気だけの記録や、あとから過去日を編集することもできます。

## 機能

- **記録**: 日付ナビ（前日 / 翌日 / 日付ピッカー）付きの入力画面。入力すると自動保存されます。その日の曜日にテーマが設定されていれば「🎯 「XXXX」についての振り返り」と表示されます。
- **チェック（デイリーチェックリスト）**: 曜日ごとにオンにした「毎日のタスク」をこなす画面。日付ナビ付きで、その日にオンのタスクを時間順に表示し、丸をタップしてチェック / 解除します（過去日も閲覧・チェック可）。上部のグラデーション進捗カードに「done/total」のリング・状況文言・**連続全達成ストリーク🔥**（全タスク完了日が連続する日数。今日が未完了でも昨日までの連続を維持表示。2日以上で表示）を出します。下部の「チェックリストを編集」からタスクを追加・編集できます。
  - タスクは **名前（必須）・参考リンク（任意URL）・メモ（最大1000字）・目安の時間（HH:MM）・オンにする曜日（月〜日の複数選択、毎日 / 平日 / 週末プリセットあり）** を持ちます。
  - 「削除」はデータを消さずに**アーカイブ**（履歴保持）します。過去日の達成状況はアーカイブ後も当時のまま正しく再現されます。
- **カレンダー**: 月表示。各日に天気マークを表示し、その下に**達成数バッジ**「2/3」（全達成=緑 / 一部=黄 / 0=グレー。対象タスクが0の日は非表示）を出します。日をタップすると内容とチェック内訳（✓ / ○）を確認でき、そのまま編集画面へ。曜日ヘッダーの下に曜日テーマの帯を表示します（隣り合う曜日が同じテーマなら1つに結合表示）。
- **週ビュー**: 月曜始まりの週表示で7日分をリスト表示。各日ヘッダーに同じ達成数バッジを出します。
- **曜日テーマ**: 曜日ごと（月〜日）に意識する「テーマ」（例:「傾聴」）を自由テキストで設定できます。設定画面で編集すると、記録画面とカレンダーに反映されます。クラウド同期を設定していれば端末間でも同期されます（未設定でもローカルで動作します）。
- **設定**: 曜日テーマの編集、JSONエクスポート / インポート（マージ・上書き）、記録件数の表示、アプリの説明。

## おまけ: ギター指板図エディタ

`public/fretboard/` に、本体とは独立した単一HTMLのギター指板図エディタを同梱しています（ビルド時にそのままコピーされ、同じ GitHub Pages で配信されます）。

公開URL: https://shoheisezaki.github.io/experience_cycle/fretboard/

- **手書き**: ペン（黒 / 赤 / 青）で指板上に自由に書き込み
- **図形プロット**: ⚪︎ ◉ ◎ △ × ◼︎ ◻︎ をパレットからドラッグして配置。弦×フレットのポジション（開放弦位置を含む）に自動で吸着
- **移動**: 配置済みの図形をドラッグで移動（吸着あり）
- **消しゴム**: ピクセル消しゴム（手書き線を部分的に消す）とオブジェクト消しゴム（図形や線をまるごと消す）の2種類
- **フレット数**: 3〜15 で選択可能（編集途中でも変更可）
- **向き**: 縦型（コードダイアグラム風）/ 横型を切り替え可能（編集途中でも変更可。書き込みは指板と一緒に回転）
- **画像保存**: PNG としてダウンロード
- **全消去 / 戻す（Undo）**: 一括初期化と操作の取り消し
- 編集内容は端末の localStorage に自動保存され、再訪時に復元されます

iPhone Safari のタッチ操作（ポインタイベント）前提で作られており、ホーム画面に追加しても使えます。

## セットアップ

必要環境: Node.js 20 以上。

```bash
# 依存関係のインストール
npm install

# 開発サーバー起動（http://localhost:5173/experience_cycle/）
npm run dev

# 本番ビルド（dist/ に出力）
npm run build

# ビルド結果のプレビュー
npm run preview

# ユニットテスト
npm test

# 型チェック
npm run typecheck
```

### アイコンの再生成

アプリアイコンは依存ライブラリなしの Node スクリプトで生成しています（`public/` に出力済み）。デザインを変更した場合のみ再生成してください。

```bash
npm run gen:icons
```

## iPhone でホーム画面に追加する手順

1. iPhone の **Safari** で https://shoheisezaki.github.io/experience_cycle/ を開く
2. 画面下部の **共有ボタン**（□に↑のアイコン）をタップ
3. メニューから **「ホーム画面に追加」** を選ぶ
4. 名前（「経験学習」）を確認して **「追加」** をタップ
5. ホーム画面のアイコンから起動すると、全画面のアプリとして使えます（オフラインでも動作します）

## GitHub Pages の有効化

このリポジトリには `main` ブランチへの push で自動デプロイする GitHub Actions（`.github/workflows/deploy.yml`）が含まれています。初回のみ以下の設定が必要です。

1. GitHub リポジトリの **Settings → Pages** を開く
2. **Build and deployment → Source** を **「GitHub Actions」** に設定
3. `main` ブランチへ push すると、テスト → ビルド → デプロイが自動実行されます

> `vite.config.ts` の `base` は `'/experience_cycle/'` に設定されています。リポジトリ名を変更する場合はここも合わせて変更してください。

## Discord リマインド通知

毎日 **21:30 JST**（cron は UTC の `30 12 * * *`）に Discord へ「記録しましょう」というリマインドを送る GitHub Actions（`.github/workflows/remind.yml`）を用意しています。手動実行（workflow_dispatch）も可能です。

Supabase が設定済み（下記「クラウド同期」参照。`SUPABASE_SERVICE_ROLE_KEY` + `VITE_SUPABASE_URL`）の場合は、メッセージに「✅ 今日のチェック: 2/3」の行が追加されます（今日対象のタスクが1つ以上あるときのみ）。Supabase 未設定・取得失敗時は従来どおりのメッセージが送られます（通知自体は失敗しません）。

### Webhook の設定手順

1. Discord で通知したいチャンネルの **設定 → 連携サービス → ウェブフック** から Webhook を作成し、**Webhook URL** をコピー
2. GitHub リポジトリの **Settings → Secrets and variables → Actions → New repository secret** を開く
3. 名前を **`DISCORD_WEBHOOK_URL`**、値にコピーした Webhook URL を貼り付けて保存

Secret が未設定の場合、リマインドの workflow は失敗せずにスキップされます。

## Discord 朝の曜日テーマ通知

毎朝 **8:30 JST**（cron は UTC の `30 23 * * *`）に、その日の曜日テーマを添えて Discord へ「おはようございます」を送る GitHub Actions（`.github/workflows/morning.yml`）を用意しています。手動実行（workflow_dispatch）も可能です。

- テーマが取得できた場合: 「☀️ おはようございます！今日も1日「XXXX」を意識して頑張りましょう！」
- テーマ未設定・未取得の場合: 「☀️ おはようございます！今日も1日頑張りましょう！」

### 設定手順

1. `DISCORD_WEBHOOK_URL` を設定します（上記「Discord リマインド通知」と共通。未設定なら朝通知もスキップされます）。
2. その日の曜日テーマを Supabase から取得するために、GitHub リポジトリの **Settings → Secrets and variables → Actions → Secrets**（**Variables ではなく Secrets**）に次の **Repository secret** を追加します。
   - **`SUPABASE_SERVICE_ROLE_KEY`** = Supabase の **Project Settings → API Keys** の **service_role / Secret key**
   > service_role キーは RLS を無視して全行にアクセスできる強い権限を持つため、**公開厳禁**です。必ず（Variables ではなく）**Secrets** に登録してください。ワークフローはこのキーをリクエストヘッダにのみ使用し、ログには出力しません。
3. あわせて、クラウド同期のセットアップで登録済みの Repository variable **`VITE_SUPABASE_URL`** が必要です（テーマ取得先の Supabase URL）。
4. 設定後、`Morning theme reminder` ワークフローを **workflow_dispatch** で手動実行するとテストできます。

`SUPABASE_SERVICE_ROLE_KEY` または `VITE_SUPABASE_URL` が未設定の場合は、テーマなしの汎用メッセージが送信されます。

## Discord チェックリストのタスクアラート

チェックリストのタスクに「目安の時間」を設定しておくと、その時刻に Discord へ「🔔 「XXXX」の時間です！」というアラートを送る GitHub Actions（`.github/workflows/alerts.yml`）を用意しています。手動実行（workflow_dispatch）も可能です。

- **仕組み**: 10分間隔（cron `*/10 * * * *`）で実行され、JST の現在時刻から見て「直近10分の窓（now-10分 〜 now）」に「目安の時間」が入っていて、その日の曜日がオンのタスクを Supabase から取得し、1タスクにつき1メッセージを送信します（メモ先頭200字・参考リンク・アプリへのリンクを含む）。
- **遅延について**: GitHub Actions のスケジュール実行には数分の遅延があり得ます。10分窓のポーリング方式のため、境界付近ではごく稀に通知の取りこぼしや重複が起こり得ます（設計上許容）。厳密な時刻厳守が必要な用途には向きません。
- **設定手順**: 「Discord リマインド通知」の `DISCORD_WEBHOOK_URL` と、「クラウド同期」の `SUPABASE_SERVICE_ROLE_KEY`（Secret）+ `VITE_SUPABASE_URL`（Variable）が必要です。どれか未設定の場合、このワークフローは失敗せずスキップされます（該当タスク0件のときも何も送らず正常終了）。

## 技術構成

- Vite + React + TypeScript
- PWA: `vite-plugin-pwa`（manifest / Service Worker / オフライン対応 / iOS向けメタタグ）
- データ保存: IndexedDB（`Dexie.js`）。任意でクラウド同期（`Supabase` + Google OAuth PKCE）
- ルーティング: `react-router-dom`（`HashRouter`。GitHub Pages でのリロード404を回避）
- スタイル: プレーンCSS（UIライブラリ不使用）。ダークモード対応
- テスト: Vitest（日付ユーティリティ・週計算・エクスポート/インポートのシリアライズ・チェックリストの対象判定/達成数/ストリーク・同期プラン）

## データについて

- 記録はこの端末のブラウザ内（IndexedDB）に保存されます。クラウド同期を設定してログインすると、Supabase 経由で複数端末と同期されます。
- 機種変更やデータ移行の際は、設定画面から **JSONエクスポート** し、移行先で **JSONインポート** してください。
- インポートは「マージ（日付ごとに新しい方を優先）」または「上書き（既存を全消去）」を選べます。

## クラウド同期のセットアップ（任意）

Google ログインでクラウド同期を有効にするには、以下を設定します。**未設定でもアプリはローカルのみで完全に動作します**（設定画面には「クラウド同期は未設定です」と表示されます）。

1. **Supabase プロジェクトを作成**: [supabase.com](https://supabase.com/) で無料プロジェクトを作成します。**Project Settings → API** から **Project URL** と **anon public key** を控えます。
2. **Google OAuth クライアントを作成**: [Google Cloud Console](https://console.cloud.google.com/) の **APIとサービス → 認証情報** で OAuth 2.0 クライアント ID（種類: ウェブアプリケーション）を作成します。**承認済みのリダイレクト URI** に次を追加します。
   ```
   https://<project-ref>.supabase.co/auth/v1/callback
   ```
   （`<project-ref>` は Supabase の Project URL のサブドメイン部分）。作成後の **クライアント ID** と **クライアントシークレット** を控えます。
3. **Supabase で Google を有効化**: Supabase の **Authentication → Providers → Google** を有効化し、上のクライアント ID / シークレットを入力して保存します。
4. **URL 設定**: Supabase の **Authentication → URL Configuration** で、**Site URL** を `https://shoheisezaki.github.io/experience_cycle/` に設定し、**Redirect URLs** にも同じ URL を追加します。
5. **スキーマを作成**: Supabase の **SQL Editor** で、このリポジトリの [`supabase/schema.sql`](supabase/schema.sql) の内容を実行します（`entries` / `weekday_themes` / `checklist_items` / `checklist_checks` テーブルと RLS ポリシーが作成されます）。このファイルは**冪等（再実行可能）**なので、すでに一部のテーブルを作成済みでも、もう一度**丸ごと実行**するだけで不足しているテーブル（チェックリスト機能を追加した場合の `checklist_items` / `checklist_checks` など）が追加されます（エラーになりません）。既存データはそのまま保持されます。
6. **GitHub に接続情報を登録**: リポジトリの **Settings → Secrets and variables → Actions → Variables**（Secrets ではなく **Variables**）に、次の2つの **Repository variables** を登録します。
   - `VITE_SUPABASE_URL` = Supabase の Project URL
   - `VITE_SUPABASE_ANON_KEY` = Supabase の anon public key
7. **再デプロイ**: `Deploy to GitHub Pages` ワークフローを再実行（または `main` に push）すると、接続情報がビルドに埋め込まれ、クラウド同期が有効になります。

> **anon key の公開について**: anon key はクライアントに埋め込まれ公開されますが、これは設計上安全です。全アクセスは Row Level Security（RLS）で保護されており、各ユーザーは自分の行（`auth.uid() = user_id`）以外を読み書きできません。

### 同期の仕組み

- 書き込みはログイン中に即時クラウドへ反映（write-through）されます。失敗しても致命的ではなく、次回のフル同期が差分を修復します。
- フル同期は、アプリ起動時（セッションあり）・ログイン成立時・オンライン復帰時・「今すぐ同期」ボタン・インポート適用後に実行されます。
- 競合は **updatedAt が新しい方を採用（Last-Write-Wins）** で解決します。削除は「空の記録（トンボストーン）」として同期され、端末間で伝播します。チェックリストのタスクはアーカイブ（`archived=true`）、チェックの解除（`checked=false`）がそれぞれトンボストーンとして伝播します。
- フル同期は `entries` → `weekday_themes` → `checklist_items` → `checklist_checks` の順に処理します。いずれかのテーブルが未作成（`supabase/schema.sql` 未実行）でも、そのカテゴリのみスキップし他の同期は継続します。

## ライセンス

個人利用向けのプロジェクトです。
