# 家計簿

毎月の収入・支出と固定費を記録する家計簿アプリです。

入力した内容は、使っている端末のブラウザの中にだけ保存されます。スマホでは「ホーム画面に追加」してから使ってください。

## レシートの読み取りに使っているもの

写真は端末の中だけで処理し、外部には送りません。`ocr/` には次のファイルをそのまま含みます。

- [tesseract.js](https://github.com/naptha/tesseract.js) / [tesseract.js-core](https://github.com/naptha/tesseract.js-core)（Apache License 2.0）
- [@tesseract.js-data/jpn](https://github.com/naptha/tessdata)（日本語の認識データ、MIT）

画面の絵には [Tabler Icons](https://github.com/tabler/tabler-icons)（MIT）を使っています。
