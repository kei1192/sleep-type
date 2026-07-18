# 睡眠タイプ診断（夜勤・シフト勤務専門）

夜勤・シフトワーカー向けの睡眠タイプ診断ツールです。
7つの質問に答えると、5軸スコアリング（体内リズム／睡眠環境／寝つき／中途覚醒／回復力）で
5つの睡眠タイプのいずれかを判定し、改善アクションと推奨アイテムを表示します。

- ビルド不要・依存ライブラリなしの `index.html` 1ファイル構成
- サーバー処理なし（API不要・維持費ゼロで動作）
- スマホ表示前提のレスポンシブデザイン

## 公開手順（GitHub Pages）

1. GitHubで新しいリポジトリを作成（例: `yakin-sleep-check`、Public）
2. このフォルダの中身をアップロード
   - Web UIなら「Add file → Upload files」で `index.html` と `README.md` をドラッグ
   - コマンドなら:
     ```bash
     git init
     git add .
     git commit -m "initial release"
     git branch -M main
     git remote add origin https://github.com/<ユーザー名>/yakin-sleep-check.git
     git push -u origin main
     ```
3. リポジトリの **Settings → Pages** を開く
4. 「Build and deployment」の Source を **Deploy from a branch** にし、
   Branch を **main / (root)** にして Save
5. 数分後、`https://<ユーザー名>.github.io/yakin-sleep-check/` で公開されます

### 独自ドメインを使う場合

Settings → Pages → Custom domain に取得済みドメインを設定し、
DNS側でCNAMEレコードを `<ユーザー名>.github.io` に向けてください。
アフィリエイト審査・SNSプロフィール掲載の信頼性の観点では独自ドメイン推奨です。

## 公開手順（Vercelを使う場合）

1. https://vercel.com にGitHubアカウントで登録
2. 「Add New → Project」でこのリポジトリをImport
3. Framework Preset は **Other** のまま Deploy
4. `https://<プロジェクト名>.vercel.app` で公開（独自ドメインも無料で設定可）

## カスタマイズ

### アフィリエイトリンクの設定（最重要）

`index.html` 内の `<script>` 冒頭にある `AFFILIATE` オブジェクトの
`url: "#"` を、ASPで発行した広告リンクに差し替えるだけです。

```js
const AFFILIATE = {
  curtain: { url: "https://（A8等で発行したリンク）" }, // 遮光1級カーテン
  ...
};
```

- リンクには `rel="sponsored"` を付与済み（Google推奨のアフィリエイト属性）
- 結果画面に「※プロモーションを含む」表記を常設済み（ステマ規制対応）

### 質問・タイプの編集

- 質問: `QUESTIONS` 配列（`w:` が各軸への加点重み）
- タイプ: `TYPES` オブジェクト（診断名・解説・アクション・アイテム）
- 質問の重みを変えた場合は `MAX_PER_AXIS`（各軸の理論上の最大値）も更新してください。
  ここがずれると判定バランスが崩れます。

### アクセス計測

Googleアナリティクス等を入れる場合は `</head>` の直前に計測タグを貼ってください。
計測すべきイベントは「開始ボタン押下」「診断完了」「アイテムリンククリック」の3点です。

## 法務・免責

- 本ツールは生活習慣のセルフチェックであり、医学的診断ではありません（画面内に免責明記済み）
- アイテム紹介の文言は薬機法に配慮し、効能を断定しない表現にしています。
  文言を編集する際も「眠れるようになる」「不眠が治る」等の表現は避けてください
- アフィリエイト運用時は特定商取引法・景品表示法（ステマ規制）の表記義務にご注意ください

## ライセンス

© YAKIN SLEEP LAB. All rights reserved.
