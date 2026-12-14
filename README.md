# モンとも 〜 なかまと そだてる ぼうけん 〜

7つの世界でなかまに出会い、育てて配合する、インストール不要のブラウザRPGです。
素のHTML・CSS・JavaScriptで作られていて、ブラウザで開くだけで遊べます。

## 遊ぶ

- https://montomo-dev.github.io/montomo-mvp/
- https://montomo-dev.pages.dev/

## 操作

- 移動・選択：↑↓←→（スマホは画面の十字キー）
- 決定：Z / Enter
- 戻る・パーティ：X / Esc
- 図鑑：D
- 今日の目標：Q
- ワープ：W
- 音の切り替え：M
- 言語：L

セーブは3つのスロットへ自動保存されます。

## 開発

ビルド不要の静的サイトです。リポジトリをクローンして `index.html` を開くか、
任意の静的サーバーで配信してください。

```bash
git clone https://github.com/montomo-dev/montomo-mvp.git
cd montomo-mvp
python3 -m http.server 8000
# http://localhost:8000 を開く
```

## メンテナンスについて

このプロジェクトは個人開発者が公開で開発・維持しています。
不具合報告や改善提案は Issue で受け付けています。

## ライセンス

MIT License（[LICENSE](LICENSE) を参照）
