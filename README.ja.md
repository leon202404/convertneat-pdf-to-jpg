# ConvertNeat — ブラウザ完結・サーバー送信ゼロの PDF JPG 変換スターター＆DPI早見表

[English](./README.md) | **日本語** | [Português (BR)](./README.pt-BR.md) | [Español](./README.es.md)

**[ConvertNeat PDFをJPG画像に変換（日本語版）](https://convertneat.com/ja?utm_source=github.com)** 向けの軽量なクライアントサイド処理リファレンスと、最小限の動作する Mozilla PDF.js スターターコード（[`starter/pdf-to-jpg-minimal.html`](./starter/pdf-to-jpg-minimal.html)）をまとめた MIT ライセンスリポジトリです。

## なぜブラウザ完結（アップロード不要）が重要なのか

請求書・契約書・確定申告書類・マイナンバー控えなどの機密 PDF は、一般的なクラウド変換サイトでは一度外部サーバーへ送信されます。**[ConvertNeat](https://convertneat.com/ja?utm_source=github.com)** は **Mozilla PDF.js + HTML5 Canvas API + JSZip** をブラウザ内で実行するため、**サーバー送信 0 バイト**・登録不要・透かしなし・回数無制限で利用できます。

> **5秒でできるオフライン検証**：ページ初回読み込み後に Wi-Fi を切断（または F12 → Network タブを開く）しても、PDF から JPG 変換・ZIP 一括保存がそのまま完了することを確認できます。

## A4 PDF の解像度（DPI）と出力ピクセル早見表

| プリセット | A4 出力サイズ | おすすめ用途 | JPG 画質目安 |
| :--- | :---: | :--- | :---: |
| **150 DPI** | `1240 × 1754 px` | LINE・メール共有、Web提出フォーム | 85%前後 |
| **200 DPI** | `1654 × 2338 px` | 領収書・業務書類提出（読みやすさと軽量さの両立） | 88%前後 |
| **300 DPI** | `2480 × 3508 px` | 印刷・契約書・細かい漢字やバーコード保存 | 90〜95% |

## ローカル検証用ミニマルコード

[`starter/pdf-to-jpg-minimal.html`](./starter/pdf-to-jpg-minimal.html) をブラウザで開くだけで、純白背景（`#FFFFFF`）合成と `URL.revokeObjectURL()` メモリ解放を備えたローカル変換の仕組みを試せます。ZIP 一括保存や 16MP スマホ保護（iPhone Safari / Android Chrome 対応）付きの完成版は [ConvertNeat 日本語版](https://convertneat.com/ja?utm_source=github.com) をご利用ください。

## ライセンス

[MIT](./LICENSE)
