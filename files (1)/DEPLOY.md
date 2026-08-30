# かづのナビ 公開手順（Vercel）

このフォルダをそのままVercelに上げれば、AIコンシェルジェが動く体験版URLが手に入ります。
所要時間：初回で15〜20分ほど。

---

## 全体像

```
あなたのブラウザ  →  Vercel上の /api/chat  →  Anthropic API
（キーは見えない）    （ここにキーを隠す）      （実際のAI）
```

APIキーはVercelの「環境変数」に入れるので、利用者のブラウザからは一切見えません。

---

## 事前に用意するもの

1. **GitHubアカウント**（無料）… https://github.com
2. **Vercelアカウント**（無料）… https://vercel.com … GitHubアカウントでそのままログインできます
3. **Anthropic APIキー** … https://console.anthropic.com → 左メニュー「API Keys」→「Create Key」で発行。
   `sk-ant-...` で始まる文字列。**一度しか表示されないのでコピーして控える。**
   ※このキーに紐づく分だけ課金されます。コンソールで使用上限（Usage limits）を月◯ドルなどに設定しておくと安心です。

---

## 手順1：GitHubにこのフォルダを置く

一番かんたんな「ブラウザだけ」の方法：

1. https://github.com/new を開く
2. Repository name に `kazuno-concierge` と入力 → 「Create repository」
3. 次の画面の「uploading an existing file」リンクをクリック
4. このフォルダの中身（`index.html`, `manifest.json`, `package.json`, `.gitignore`, `api` フォルダ）を
   **フォルダごとドラッグ＆ドロップ**
   - `api/chat.js` が `api` フォルダの中に入ったままアップロードされることが重要です
5. 下の「Commit changes」を押す

> Git操作に慣れていれば、`git init → add → commit → push` でも同じです。

---

## 手順2：Vercelにデプロイ

1. https://vercel.com にGitHubアカウントでログイン
2. 「Add New...」→「Project」
3. さっき作った `kazuno-concierge` リポジトリの「Import」を押す
4. **Environment Variables（環境変数）** の欄を開き、次を1つ追加：
   - **Name（キー名）**： `ANTHROPIC_API_KEY`
   - **Value（値）**： 控えておいた `sk-ant-...` のキーを貼り付け
5. 「Deploy」を押す
6. 1〜2分待つと「Congratulations」→ 公開URL（例：`https://kazuno-concierge.vercel.app`）が出ます

このURLをスマホで開けば、AIコンシェルジェが動きます。QRコードにして配ってもOK。

---

## 動作確認

- コンシェルジェタブで「半日で回るモデルコースは？」と送って、AIが鹿角の案内を返せば成功。
- 返らない場合は下の「困ったとき」を確認。

---

## 困ったとき

**AIが「AI応答の取得に失敗しました」と返す**
→ 環境変数 `ANTHROPIC_API_KEY` の名前のスペルミス、または値の貼り間違い。
　Vercelの Project → Settings → Environment Variables で確認・修正 →
　Deployments → 最新のものの「…」→ Redeploy。

**「利用が集中しています」と出る**
→ レート制限（1時間30通）に当たっています。仕様どおりの動作です。
　人数が多い体験会なら `api/chat.js` の `MAX_PER_HOUR` の数字を増やして再アップロード。

**画面が真っ白**
→ `api` フォルダの中に `chat.js` が入っているか、GitHub上で確認。
　`index.html` がリポジトリの一番上の階層にあるか確認。

---

## 体験会が終わったら

- 使わなくなったら Vercel の Project を削除、または Anthropic コンソールでAPIキーを無効化すれば、
  それ以降の課金は止まります。

---

## この先の本番化メモ

- **クーポンのLINE連携**：`index.html` 内の「LINEで受け取る」ボタンの `alert(...)` を、
  実際のLINE公式アカウントのクーポンURLへの遷移（`window.location.href = "https://..."`）に置き換える。
- **加盟店データ**：`index.html` の `SPOTS` を実際の加盟店に差し替え。
- **多言語**：将来対応。UIラベルとAIプロンプトを言語ごとに切り替える構造を足す。
