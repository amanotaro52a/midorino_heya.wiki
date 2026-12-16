本アプリケーションのCSSレイアウトは、Bootstrap5というフロントエンドフレームワークを使用しました。このフレームワークを導入することで、ビューファイルのHTMLタグに直接デザインスタイルを定義するだけでレイアウトを簡単に作ることができます。例えば、ヘッダーのレイアウトを作成するとき、通常ならCSSスタイルシートを用意しなければならない所、背景色(`bg-white`)や区切り線(`border-bottom` `border-success`)といったようにBootstrap5独自のクラスを定義するだけでレイアウトが生成できるようになります。

**例：Bootstrap5によるヘッダーのデザイン**
```
<header class="border-bottom border-success sticky-top">
  <nav class='navbar navbar-expand-lg navigation navbar-light bg-white'>
  ...コンテンツ...
  </nav>
</header>
```

# カードレイアウト
本アプリケーションの各所フォームに使われているカードレイアウトとは、画像や見出し、説明文、ボタンなどの関連情報を四角い「カード（タイル）」単位の枠にまとめて並べるUI・Webデザインの手法です。Bootstrap5では、`card-body`クラスを定義するだけで実装できるようになります。カードレイアウトのメリットは、スマートフォンで閲覧するときに画面縮小によるデザインが歪にならない（レスポンシブ対応)のが特徴です。

例：ログイン画面の入力フォーム(一部抜粋)
```
<div class="card-body p-5">
      <h1 class="card-title h4 mb-4 fw-bold"><%= t('.title') %></h1>
      ...入力フォーム...
</div>
```

ブラウザで表示 | スマートフォンで表示
-- | --
<img width="1000" height="700" alt="ログイン（デスクトップ版）" src="https://github.com/user-attachments/assets/8f612eca-9d54-44a4-bdf8-4eaab53d5d70" /> | <img width="256" height="555" alt="ログイン画面（スマートフォン版)" src="https://github.com/user-attachments/assets/44ac5046-e250-45a7-95ae-1d5d82f98010" />


<!-- notionvc: d7b35d7e-525f-4852-8e00-d22c17daafc0 -->



