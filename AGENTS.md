# coleaders.github.io

## サイト概要

Co-leaders（柴田純治 × 土屋志帆の夫婦コーチング事業）の GitHub Pages サイト。
カスタムドメイン: www.co-leaders.co.jp

## 技術スタック

- 純粋な HTML5 + CSS + jQuery（ビルドツールなし）
- Jekyll 等の静的サイトジェネレーターは使用していない
- PHP: `get-feed.php` で外部 RSS フィード取得（サードパーティブログ等を表示するため）
- GitHub Pages（master ブランチ push で自動デプロイ）

## ローカル確認

```bash
# 静的HTMLのみ確認する場合
python3 -m http.server 8000

# get-feed.php（外部RSS取得）も動かす場合は PHP CLI が必要
php -S localhost:8000
```

`get-feed.php` を動かさない場合、外部 RSS を読み込んでいる箇所の表示は崩れる。

## デプロイ

master ブランチに push するだけで GitHub Pages に自動反映される。

## サイト構成

- `index.html` — トップページ
- `about/` — 私たちについて（story01〜03）
- `for_you/` — 個人向けサービス
- `couple_family/` — カップル・ファミリー向け
- `organizations/` — 企業・組織向け
- `contact/` — お問い合わせ
- `vow_renewal/` — Vow Renewal（誓いの更新）ランディング（`index.html` / `entry.html`）
- `book_koushin_sei/` — 書籍関連ページ（独自 `book.css`）
- `english/` — 英語版（同構成）
- `css/` — スタイルシート群（`style.css` がメイン、`common.css` / `layout*.css` で構造化）
- `js/` — jQuery・プラグイン（`common.js`, `jquery.bgswitcher.js`, `html5shiv.js` 等）
- `img_cmn/` — ヘッダーロゴ・フッターロゴ・OGP 画像など共通素材
- `pdf/` — 配布 PDF（メディア掲載 PDF 等）

## 注意事項

- Google Analytics ID: `G-B4TPPJF379`（各ページに埋め込み済み）
- 日本語版と英語版でほぼ同一の構成を手動で維持している（`index.html` ⟷ `english/index.html` 等）— コンテンツ変更時は必ず両方を更新する
- 画像は各セクションの `img/` フォルダに格納
