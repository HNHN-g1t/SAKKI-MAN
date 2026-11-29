# SAKKI-MAN 作業メモ（Claude 向け）

中学受験・社会の暗記ヒーロー「サッ記マン」のアプリと動画案。キャラ設定は [docs/character.md](docs/character.md)。

## 公開URL（スマホで確認する場所）

メインは Vercel（ユーザーがスマホで見るのはこちら）:

- 入口: https://sakki-man.vercel.app/
- 日本地図タップクイズ: https://sakki-man.vercel.app/japan-map-quiz/

予備に GitHub Pages（https://hnhn-g1t.github.io/SAKKI-MAN/）。

main に push すると、Vercel（`vercel.json`）と GitHub Actions（`.github/workflows/pages.yml`）の両方が `tools/build_site.py` でビルドして公開する（1〜2分）。

## 作業ルール

- 質問されたら、まず質問に答える。制作・変更は、必要なら進めてよいか確認してから着手する。
- 確率・集計など数値が絡むものは、必ずコードを実行して結果を出す（暗算・推定で答えない）。
- 変更したら README.md「最近の変更」の先頭に `日付 Claude：内容` を1行足す。
- 検証が通ったら main に push まで済ませる（スマホで見られないと終わっていない）。
- **デザインの好み・却下・こだわりが新しく出たら、ME リポジトリ（https://github.com/HNHN-g1t/ME）に書き足して push する。** このアプリ（日本地図タップドリルなど）固有のことは「サッ記マンのデザイン趣向.md」、ほかのアプリにも通じることは「アプリの基本設計思想.md」に一般化して書き、その「更新履歴」に1行足す。画面やデザインの作業の前には、その2つを先に読む。このリポジトリにはデザインの好みを新しく書かない（README は ME へのリンクだけ）

## 日本地図タップクイズ（apps/japan-map-quiz）

詳しい仕様・座標系・はまりどころは [apps/japan-map-quiz/HANDOFF.md](apps/japan-map-quiz/HANDOFF.md)。

- `index.html` はビルドの出力。直接編集しない。`src/template.html` を直す
- ビルド（Windows は `py -3`、それ以外は `python3`）:

  ```
  py -3 apps/japan-map-quiz/tools/build.py
  ```

- ビルドした `index.html` も必ずコミットする。忘れると Actions の「ビルド忘れチェック」で公開が止まる
- 検証: ビルド → ブラウザで index.html を開き、HANDOFF.md「動作確認」の観点（県48要素・375px幅・沖縄の切り替え・目ボタン・コンソールエラーなし）を見る
- 作り方の決まり：画面とプログラムは1つの HTML ファイル（`src/template.html` → `tools/build.py` で `index.html`）。BGM だけ別ファイル（`bgm/` の mp3 2曲）。JavaScript のライブラリは使わない（文字は Google Fonts）。記録は端末の中（localStorage）に自動保存し、古い記録は形が変わっても引きつぐ。DBG のお試し記録と本当の記録はまぜない。色は `:root` とダークの2か所の変数でだけ決め、文字と背景のくらべやすさは `tools/contrast.py` で確かめる
- 確認テスト: `node apps/japan-map-quiz/tools/check.js`（全問題を正解・不正解で答える・4択の選択肢・禁則・やり直し。320/375px）。push すると GitHub Actions（`.github/workflows/check.yml`）でも走る

## 3D日本地図

別のリポジトリ https://github.com/HNHN-g1t/japan-map に移した（2026-11-25。公開は https://nipppon-map.vercel.app/ 。japan-map.vercel.app は別の人のサイト）。こちらには置かない。ドリルの県の形（`apps/japan-map-quiz/data/` の paths.json・hoppo.json・lakes.json）を直したら、japan-map の `tools/source/` にも写して標高データを作り直す。

## iOS アプリ（mobile/）

Capacitor で Web 版（タイトル画面＋日本地図ドリル）を包んだ iOS アプリ。手順は [mobile/README.md](mobile/README.md)。

- 中身は `python3 mobile/build_www.py`（_site を www にうつし、フォントをアプリ内のものに差しかえる）→ `cd mobile && npx cap sync ios`
- Web 版を直したら、アプリにも入れるには Mac で `npm run sync` してビルドしなおす
- iPhone 専用・縦向き・iOS 16 以上。バンドルID は `com.hnhn.Sakkiman`（`capacitor.config.json` と Xcode の両方）。Team は NQCJ6W3845
- App Store の説明文・審査メモ・スクリーンショットは `docs/appstore/`。プライバシーポリシーとサポートのページは `site/privacy/`・`site/support/`（App Store に URL を載せているので消さない）

## ファビコン

元画像は `site/favicon-source.webp`。差し替えたら `py -3 tools/build_icons.py`（Pillow が必要）で `site/` に各サイズを作り直す。`site/` のファイルは公開サイトの直下に置かれる（元画像は除く）。アプリのページからは `../favicon.ico` などで参照する。
スマホはアイコンを強く覚え込むので、画像を差し替えたら `site/index.html`・`src/template.html`・`site/manifest.webmanifest` の `?v=` の数字を上げる。

## アプリを増やすとき

`apps/<名前>/` に置き、`tools/build_site.py` の `APPS` に1行足す。入口ページ `site/index.html` は今はタイトル画面（絵＋「はじめる」で日本地図タップドリルへ）なので、アプリを増やすときは入口の作りを相談する。
