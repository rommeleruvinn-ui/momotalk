# momotalk

LINEのChrome拡張（3.7.2）をMomoTalk風の見た目にする自分用リポジトリ。**非公開のまま使う。**

## 中身
- `momotalk/momotalk.css` … デザイン本体。色は先頭の `:root` で変えられる
- `momotalk/logo.jpg` … ヘッダーのロゴ
- `index.html` … 上のCSSを読み込む1行を追加済み

## 反映のしかた
1. GitHub Desktopで「Fetch origin」→「Pull origin」
2. `arc://extensions` でこの拡張の「↻（再読み込み）」を押す
3. LINEを開き直す

## LINEがアップデートしたら
新しいバージョンのフォルダの中身をこのフォルダに上書きして、`_metadata` を消す。
`index.html` の `<link href="/momotalk/momotalk.css" rel="stylesheet">` が消えるので、`</head>` の前に付け直す。
