# CLAUDE.md

このファイルは、このリポジトリで作業する Claude Code (claude.ai/code) への指針を提供します。

## Next.jsのバージョンに関する注意

本プロジェクトの `AGENTS.md` に以下の警告があります: 「これはあなたの知っているNext.jsではない — バージョンが異なり破壊的変更があるため、コードを書く前に `node_modules/next/dist/docs/` のガイドを読み、非推奨通知に注意すること」。フロントエンドのコードを編集する前に必ず確認してください。

## プロジェクト概要

日経平均 (Nikkei 225) の「恐怖と強欲指数 (Fear & Greed Index)」の履歴データを可視化する Next.js ダッシュボードアプリケーションです。同ワークスペースの `fear_and_greed_index_for_jp` が生成する日次ログ（`data_YYYYMMDD.json`）を読み込んで時系列チャート化する**表示専用**アプリです。スコアの計算はすべて `fear_and_greed_index_for_jp` 側で行います。`scripts/` には旧方式の補完スクリプトが残っていますが、**今の記録には使いません**（下記）。

## コマンド

```bash
npm install
npm run dev      # http://localhost:3000（.env.localのPORTで変更可、デフォルト3000）
npm run lint
npm run build
```

`npm run dev` / `npm run start` は直接 `next` を呼ばず、`run-server.js` 経由で起動する。このスクリプトが `.env.local`（無ければ `.env`）内の `PORT=` を正規表現で抽出し `next dev/start -p <PORT>` として渡す。Next.js自身も`.env.local`を自動読み込みするが、それはCLIのポート決定より後に走るため、ポート番号だけはこの薄いラッパー経由にしている（`ch-cast-reviews-analyzer/frontend/run-server.js` と同じパターン）。`next build` はポート待受を行わないため素通しで `next build` を実行する。

**`scripts/` の補完スクリプト（`update-history-*.js`、`interpolate-missing-dates.js`）は実行しない。** 旧方式の計算式や補間値で `DRIVE_DIR` の記録を直接上書きするため、今の記録（`version: 3`、過去1年の中での順位）が壊れる。過去分の計算し直しは、`fear_and_greed_index_for_jp` で次を実行する。
```bash
node scripts/fetchData.js --from YYYY-MM-DD
```
自動テストは設定されていません。

## CI

`.github/workflows/fossa-analysis.yml` — `main`/`master` への push と pull request をトリガーに FOSSA でライセンス・脆弱性スキャンを実行する（`test: true` のためポリシー違反時はCIを落とすQuality Gate構成）。言語・パッケージマネージャのセットアップステップは未設定のままコメントアウトされている。

## アーキテクチャ

**データソース**: 独自のデータ取得スクリプトは持たず（フェッチ自体は `fear_and_greed_index_for_jp/scripts/fetchData.js` が担当）、`src/app/page.js` の `getFearAndGreedHistory()` が以下の優先順でログディレクトリを探して読み込む:
1. `driveDir`（環境変数 `DRIVE_DIR` で設定。コード側にデフォルト値は持たない）— 設定されておらず、または存在しないパスの場合は2にフォールバック
2. `../fear_and_greed_index_for_jp/public/log`（**旧方式の記録**。今の記録は `public/log_v2` なので、`DRIVE_DIR` の設定は事実上必須。同階層に `fear_and_greed_index_for_jp` が無いと機能しない）

`DRIVE_DIR` は `.env.local`（`.env.example` をコピーして作成、git管理対象外）で設定する。Next.js側（`page.js`）は自動読み込みされるため追加設定不要だが、`scripts/*.js` は Next.js CLIを経由しない単発実行のため `scripts/env.js`（共有の軽量`.env.local`ローダー、外部ライブラリ非依存）を介して同じ値を取得する。両者ともコード上に本番パスのデフォルト値は埋め込まれていない（環境依存の値をリポジトリに含めない方針）。

いずれも存在しなければ空配列を返しダッシュボードは空表示になる。`export const dynamic = 'force-dynamic'` によりビルド時ではなくリクエスト時に毎回ファイルシステムを読み直す。

`page.js` は各 `data_*.json` の `indicators` 配列（`{name, score, ...}` の配列）を、`name` をスネークケース化したキー（例: `"Market Momentum"` → `market_momentum`）にフラット化してからチャート用オブジェクトへ整形する。指標名を変更する場合、このキー正規化ロジック（括弧除去→トリム→空白をアンダースコアに→小文字化）と `Dashboard.js` 側の参照キーの両方を揃える必要がある。

**`src/components/Dashboard.js`**（約570行、クライアントコンポーネント）— タイムフレーム切り替え（1M/3M/ALL）、指標の表示/非表示トグル、日経平均株価との重ね描画、ホバー時の詳細表示などを `useState`/`useMemo` で管理する単一の大きめコンポーネント。`sentimentColors` / `indicatorDetails` などの表示用マッピングをここで定義しているため、指標を追加/変更する際は `page.js` のキー正規化ロジックと合わせてここも更新が必要。

**記録の新しさ** — `page.js` の `getStaleDays()` は、最新の記録が6日（`STALE_THRESHOLD_DAYS`、年末年始の休場を考慮）を超えて古いと日数を返し、`Dashboard.js` が警告を出す。欠けた指標は、各JSONの `missing` をもとにゲージの下に表示する。期間の切り替えは営業日の件数で数える（1M=21件、3M=63件）。

**配信** — Tailscale Serve のサブパスで配信するときは、`.env.production.local` の `NEXT_ASSET_PREFIX` で JS・CSS の取得元を切り替える（`next.config.mjs`。`basePath` は使わない）。この値はビルド時に効くので、変えたら `npm run build` をやり直す。設定したままのビルドをローカルで開くと、JS・CSS は配信先のURLから読み込まれる。

**`scripts/*.js`（旧方式。実行しない）** — 旧計算式の記録を後から上書き・補完するための単発スクリプト。
- `update-history-prices.js` / `update-history-vi.js` は Yahoo Finance、`update-history-jpx.js` / `update-history-margin.js` は `nikkei225jp.com` からデータを再取得し、記録を書き換える。後者の取得元は robots.txt で自動アクセスが禁止されている。
- `interpolate-missing-dates.js` は、記録が無い日を前後の値から補間して作る。今の方式では、欠けた値を補間で埋めない。
- いずれも `scripts/env.js` 経由で `DRIVE_DIR` を取得し、そこにあるファイルへ直接書き込む。

## ドキュメント

`AGENTS.md`（`CLAUDE.md` から `@AGENTS.md` として参照されるのではなく、本ファイル冒頭に転記済み）以外に、専用の `docs/` ディレクトリはありません。

- `README.md` — 機能一覧・データフローのmermaid図・セットアップ手順・`scripts/`一覧・ディレクトリ構成を日本語でまとめた利用者向けドキュメント。内容は本ファイルとも矛盾なく、実装が変わったら両方の更新が必要。
- `SECURITY.md` — GitHubテンプレートの雛形のまま（バージョン表・報告手順ともプレースホルダ）で、このプロジェクト固有の内容には未編集。参照する価値はない。
