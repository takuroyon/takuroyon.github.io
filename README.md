# Willumin — website

Willumin（意思を感じる光）の1ページサイト。静的ファイルだけなので、GitHub Pages でそのまま公開できます。

## 公開（GitHub Pages）
1. GitHub に空のリポジトリを作り、このフォルダを push する。
2. リポジトリの Settings → Pages で、Source を「Deploy from a branch」、Branch を `main` / `/ (root)` にする。
3. 数分で `https://<ユーザー名>.github.io/<リポジトリ名>/` に出ます。

## ドメインを取ったら
編集元（`willumin-web`）で、ドメインを付けて書き出し直します。

    python3 design/export-site.py ../willumin-site willumin.com

canonical・言語切替・OGP 画像の URL がそのドメインになり、`CNAME` ができます。
そのあと Settings → Pages の Custom domain に同じドメインを入れ、DNS を GitHub Pages に向けます。

ドメインが決まるまでは、それらの URL 行を外して書き出しています（仮の example.com を出さないため）。
そのため、SNS に貼ったときのプレビュー画像はまだ出ません。

## 中身
- `index.html` … ページ本体（CSS・JS・日英の文言を含む）
- `favicon.svg`
- `media/` … 動画・画像（ページが使うものだけ）
- `.nojekyll` … GitHub Pages に加工させないため

`media/film-1080.mp4` は約 46MB です（GitHub の上限 100MB 以内）。
