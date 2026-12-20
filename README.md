# ConvertNeat — Local Browser PDF to JPG Starter & DPI Reference

**English** | [日本語](./README.ja.md) | [Português (BR)](./README.pt-BR.md) | [Español](./README.es.md)

A minimal, MIT-licensed browser-local PDF to JPG starter ([`starter/pdf-to-jpg-minimal.html`](./starter/pdf-to-jpg-minimal.html)) and resolution quick-reference companion for **[ConvertNeat PDF to JPG Converter](https://convertneat.com/?utm_source=github.com)**.

## Why Zero-Upload Client-Side Conversion Matters

Most online PDF tools upload contracts, tax returns, bank statements, and ID scans to remote servers—and HTTPS only encrypts transit, not third-party server storage. With **[ConvertNeat](https://convertneat.com/?utm_source=github.com)**, **Mozilla PDF.js + HTML5 Canvas + JSZip** run strictly inside your browser tab:

- **0 bytes uploaded**: Verify yourself by letting the page load, disconnecting Wi-Fi (or opening `F12 → Network`), and converting completely offline.
- **Full-page rendering**: Converts every complete PDF page (text, tables, signatures, stamps) into numbered JPGs or a single batch ZIP—not just embedded pictures.
- **No sign-up, no watermarks, no daily quota**: Free 150 / 200 / 300 DPI export with a 60%–100% JPEG quality slider.
- **Mobile Safari & Android Chrome safe**: Sequential page rendering with `#FFFFFF` opaque paper backdrop and automatic `URL.revokeObjectURL()` cleanup.

## DPI & Output Pixel Quick-Reference Table

| Preset | A4 (`210 × 297 mm`) | US Letter (`8.5 × 11 in`) | Best Use Case | Recommended Quality |
| :--- | :---: | :---: | :--- | :---: |
| **150 DPI** | `1240 × 1754 px` | `1275 × 1650 px` | Web portals, chat sharing, slide decks | 85–88% |
| **200 DPI** | `1654 × 2338 px` | `1700 × 2200 px` | Everyday forms, study notes, receipts | 88% |
| **300 DPI** | `2480 × 3508 px` | `2550 × 3300 px` | Print, OCR, fine footnotes, contracts, barcodes | 90–95% |

## Minimal Runnable Starter

Open [`starter/pdf-to-jpg-minimal.html`](./starter/pdf-to-jpg-minimal.html) directly in a modern browser (or serve locally with `npx serve .`) to inspect a ~90-line pure-client PDF.js → Canvas → JPEG pipeline with opaque white compositing and memory revocation.

For the full offline-ready app with selectable thumbnails, 3-page local sample PDF, and JSZip batch archives:

- English: [ConvertNeat PDF to JPG Converter](https://convertneat.com/?utm_source=github.com)
- 日本語: [PDFをJPG画像に変換 無料](https://convertneat.com/ja?utm_source=github.com)
- Português (BR): [Converter PDF para JPG Grátis](https://convertneat.com/pt-BR?utm_source=github.com)
- Español: [Convertir PDF a JPG Gratis](https://convertneat.com/es?utm_source=github.com)

## License

[MIT](./LICENSE)
