# pure

html/scss

・live sass compiler
・live server

## テンプレート置換

index.html の `{{...}}` を案件ごとに書き換える。

| 置換              | 内容                                | 例                           |
| ----------------- | ----------------------------------- | ---------------------------- |
| `{{title}}`       | ページタイトル                      | `会社概要｜サイト名`         |
| `{{description}}` | ページの説明文                      |                              |
| `{{url}}`         | そのページの URL                    | `https://example.com/about/` |
| `{{siteName}}`    | サイト名                            |                              |
| `{{siteUrl}}`     | サイトトップの URL（末尾 `/` あり） | `https://example.com/`       |

- `og:type` はトップ `website`、下層ページ `article`
- 構造化データ（`application/ld+json`）はトップページのみ。下層ページでは削除する
- X のアカウントがある場合は `twitter:site` のコメントアウトを外す

## 用意する画像

`assets/img/` に配置する。

| ファイル                     | サイズ   |
| ---------------------------- | -------- |
| `ogp.jpg`                    | 1200×630 |
| `favicon.ico`                | 32×32    |
| `android-chrome-192x192.png` | 192×192  |
| `apple-touch-icon.png`       | 180×180  |

## ライブラリ

CDN は使わず `assets/js/lib/` `assets/css/lib/` に配置。

| ライブラリ           | バージョン |
| -------------------- | ---------- |
| jQuery               | 4.0.0      |
| GSAP / ScrollTrigger | 3.15.0     |
| Modaal               | 0.4.4      |
| Swiper               | 14.4.0     |

## SCSS

新しいパーシャルの先頭で `@use "../import/global" as *;` を書くと、変数・関数・mixin が使える。
