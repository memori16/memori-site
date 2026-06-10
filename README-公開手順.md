# memori サイト 公開手順（Netlify Drop / 5分）

このフォルダ（`memori-site`）が、そのまま公開できる完成済みの静的サイトです。
サーバー処理なし（HTML+CSS+画像のみ）。

## 構成（デザイン・内容は memori と dareda で分離）

```
memori-site/
├ index.html        🌲 memori ブランドトップ（深緑×生成り・芽を森に。）
├ style.css         🌲 memori テーマ
├ dareda-icon.png   （トップのプロダクトカード用）
└ dareda/           🌸 ダレダ専用区画（ピンク・独立テーマ）
   ├ index.html     紹介ページ（特徴・ダレダ コア ¥1,100）
   ├ style.css      ダレダ テーマ
   ├ privacy.html   プライバシーポリシー
   ├ support.html   サポート（FAQ・問い合わせ）
   ├ terms.html     利用規約
   ├ tokushoho.html 特定商取引法に基づく表記
   └ dareda-icon.png
```

---

## いちばん簡単な公開方法: Netlify Drop（無料・コード不要）

1. ブラウザで **https://app.netlify.com/drop** を開く
2. この `memori-site` フォルダを、ページ上にドラッグ&ドロップ
3. 数秒で `https://○○○○.netlify.app` という公開URLが発行される
4. （任意）無料アカウント登録（Googleログイン可）すると、URLを
   `memori-apps.netlify.app` のように好きな名前に変えられて、消えずに残ります

> ドメインを後で独自ドメイン（例: memori.app）に変えても、
> App Store Connect のURL欄を更新するだけでOK（アプリ再申請は不要）。

更新したい時は、Netlify にログインした状態で Deploys タブを開き、
同じフォルダをもう一度ドラッグ＆ドロップすれば上書き公開されます。

## 代替: GitHub Pages（自分で長期管理したい場合）
1. GitHub で公開リポジトリを作成し、このフォルダの中身をアップロード
2. リポジトリ設定 → Pages → Branch を `main` / `(root)` に
3. `https://<ユーザー名>.github.io/<リポジトリ名>/` で公開される

---

## 公開できたら（App Store Connect の入力）

発行された公開URLを、App Store Connect の以下の欄に入れます
（**ダレダの文書は `/dareda/` 配下**になった点に注意）:

| App Store Connect の項目 | 入れるURL |
|---|---|
| プライバシーポリシーURL（必須） | `https://（公開URL）/dareda/privacy.html` |
| サポートURL（必須） | `https://（公開URL）/dareda/support.html` |
| マーケティングURL（任意） | `https://（公開URL）/dareda/` |

公開URLが決まったら教えてください。どこに何を入れるか最終確認します。
