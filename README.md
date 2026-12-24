# n225-fear-and-greed-graph 📈

日経平均（Nikkei 225）版「恐怖と強欲指数 (Fear & Greed Index)」の蓄積された日次履歴データを時系列チャートとして可視化し、統計的な分析インサイトを提供する Next.js ダッシュボードアプリケーションです。

---

## 📌 概要

本プロジェクトは、姉妹プロジェクトである **[`fear_and_greed_index_for_jp`](../fear_and_greed_index_for_jp)** が日次バッチで記録したログデータ（`data_YYYYMMDD.json`）を自動的に集約し、日経平均株価の推移や7つの構成指標と重ね合わせて分析できる高機能な履歴ダッシュボードを提供します。

```mermaid
graph LR
    A[fear_and_greed_index_for_jp<br>日次バッチ実行] -->|data_YYYYMMDD.json| B[(日次の記録<br>public/log_v2)]
    B -->|動的読み込み force-dynamic| C[n225-fear-and-greed-graph<br>Next.js App Router]
    C --> D1[サークルゲージ<br>最新/ホバー時点判定]
    C --> D2[時系列チャート<br>株価・7指標重ね合わせ]
    C --> D3[統計パネル<br>平均/最高/最安/ゾーン分布]
```

---

## ✨ 主な特徴

- 📈 **高機能インタラクティブ時系列チャート**:
  - `Recharts` による美しいグラデーションエリアチャート（総合スコア推移）
  - **日経平均株価 (N225)** の折れ線チャート同時プロット
  - 期間切り替え（`1M` / `3M` / `ALL`）
  - ホバー時の詳細データツールチップ＆メーター連動
- 🎛️ **7つの構成指標の重ね合わせトグル**:
  - 各算出要素（Market Momentum, Stock Price Strength, Stock Price Breadth, Junk Bond Demand, Market Volatility, Safe Haven Demand, Leveraged ETF Demand）を個別にオン/オフしてグラフ上に重畳表示可能
- 📊 **ヒストリカル統計インサイト**:
  - 選択期間内の **平均スコア・最高値（記録日）・最安値（記録日）**
  - **センチメントゾーン滞在日数分布**（Extreme Fear / Fear / Neutral / Greed / Extreme Greed の滞在日数と割合プログレスバー）
- 🔄 **柔軟なデータソース統合**:
  - `DRIVE_DIR` で指定したフォルダの日次の記録を読み込み
  - リクエストごとの動的リロード（`force-dynamic`）
- ⚠️ **データの状態の表示**:
  - 取得できなかった指標がある日は、使った指標の数と欠けた指標を表示
  - 記録が6日を超えて更新されていないときに警告を表示

各指標の点数は、過去1年の中での順位（0〜100）です。計算方法は `fear_and_greed_index_for_jp` の README を参照してください。

---

## 🏗️ システム要件 & 技術スタック

- **フレームワーク**: [Next.js 16](https://nextjs.org/) (App Router, Server Components & Client Components)
- **UI / スタイリング**: [React 19](https://react.dev/), [Tailwind CSS v4](https://tailwindcss.com/), [Lucide React](https://lucide.dev/)
- **チャートライブラリ**: [Recharts 3.9](https://recharts.org/) (`ComposedChart`, `Area`, `Line`)

---

## 🚀 セットアップ & 実行方法

### 1. パッケージのインストール
```bash
cd n225-fear-and-greed-graph
npm install
```

### 2. データソースの準備
本アプリは以下の優先順位で日次ログファイル（`data_YYYYMMDD.json`）を走査します:
1. **`DRIVE_DIR`で指定したディレクトリ**（`fear_and_greed_index_for_jp/public/log_v2` の絶対パスを `.env.local` に設定する。コード側にデフォルト値はない）
2. **ローカルフォールバック**: `../fear_and_greed_index_for_jp/public/log`（`DRIVE_DIR`が未設定、または存在しないパスの場合。**旧方式の記録**なので、ふだんは使わない）

> **Note**: ローカル環境で実行する場合は、同階層の `fear_and_greed_index_for_jp` で `node scripts/fetchData.js` を実行して記録を作り、その `public/log_v2` を `DRIVE_DIR` に設定してください。

`.env.example` を `.env.local` としてコピーし、`DRIVE_DIR` を設定してください（`.env.local` はgit管理対象外）。
```bash
cp .env.example .env.local
# .env.local を編集して DRIVE_DIR を設定
```

### 3. 開発用サーバーの起動
```bash
npm run dev
```
ブラウザで [http://localhost:3000](http://localhost:3000) にアクセスします。

ポート番号を変更したい場合は `.env.local` に `PORT=xxxx` を追加してください（未設定時はデフォルトの3000番）。

### 4. 本番ビルド & 起動
```bash
npm run build
npm start
```

---

## 🛠️ `scripts/` について（旧方式・実行しない）

`scripts/` には、旧方式の記録を補正するためのスクリプト（`update-history-*.js`、`interpolate-missing-dates.js`）が残っています。

> **注意**: 実行すると、`DRIVE_DIR` にある今の記録が旧方式の値で上書きされます。過去分を計算し直すときは、`fear_and_greed_index_for_jp` で `node scripts/fetchData.js --from YYYY-MM-DD` を実行してください。

---

## 📁 ディレクトリ構成

```text
n225-fear-and-greed-graph/
├── public/
├── scripts/                          # 旧方式の補正スクリプト（実行しない）
│   ├── env.js                        # .env.local読み込み・DRIVE_DIR解決の共有ローダー
│   ├── interpolate-missing-dates.js  # 欠損日の補間
│   ├── update-history-jpx.js         # JPX指標の再取得・更新
│   ├── update-history-margin.js      # 信用評価損益率の再取得・更新
│   ├── update-history-prices.js      # 日経平均株価の再取得・更新
│   └── update-history-vi.js          # 日経VIの再取得・更新
├── src/
│   ├── app/
│   │   ├── layout.js                 # ルートレイアウト
│   │   ├── page.js                   # ログ集約・データ整形 (Server Component)
│   │   └── globals.css               # グローバルスタイル
│   └── components/
│       └── Dashboard.js              # メインチャート・統計ダッシュボード (Client Component)
├── run-server.js                     # .env.local/.envのPORTを読み取りnext dev/startを起動するラッパー
├── .env.example                      # DRIVE_DIR・PORT設定例（.env.localとしてコピーして使用）
└── package.json
```

---

## 🔗 関連プロジェクト

- **[`fear_and_greed_index_for_jp`](../fear_and_greed_index_for_jp)**:
  日経平均および東証プライム市場のデータから「恐怖と強欲指数」を日次バッチで算出し、最新状態を表示するメインアプリ。
