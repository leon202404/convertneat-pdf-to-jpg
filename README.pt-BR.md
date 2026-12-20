# ConvertNeat — Guia e Starter Local de Conversão de PDF para JPG (Zero Upload)

[English](./README.md) | [日本語](./README.ja.md) | **Português (BR)** | [Español](./README.es.md)

Repositório MIT leve com um exemplo executável mínimo em Mozilla PDF.js ([`starter/pdf-to-jpg-minimal.html`](./starter/pdf-to-jpg-minimal.html)) e tabela rápida de DPI para conversão 100% local de PDF para JPG no navegador com o **[ConvertNeat](https://convertneat.com/pt-BR?utm_source=github.com)**.

## Por que converter PDF para JPG direto no navegador?

Boletos, notas fiscais, contratos e documentos com CPF ou RG não precisam sair do seu aparelho. Diferente de sites tradicionais onde o HTTPS protege apenas o envio ao servidor, o **[ConvertNeat (Português)](https://convertneat.com/pt-BR?utm_source=github.com)** executa **Mozilla PDF.js + HTML5 Canvas + JSZip** localmente na aba do navegador — **0 bytes enviados**, grátis, sem cadastro, sem marca d'água e sem limite diário.

> **Teste de privacidade em 5 segundos**: após carregar a página, desligue o Wi-Fi (ou abra `F12 → Network`) antes de escolher seu PDF. A conversão de PDF para JPG e o download em ZIP continuam funcionando totalmente offline.

## Tabela Rápida de DPI (A4)

| Resolução | Dimensões (A4) | Melhor Uso | Qualidade JPG |
| :--- | :---: | :--- | :---: |
| **150 DPI** | `1240 × 1754 px` | WhatsApp, e-mail e portais leves | 85–88% |
| **200 DPI** | `1654 × 2338 px` | Apostilas, notas e comprovantes | 88% |
| **300 DPI** | `2480 × 3508 px` | Impressão, códigos de barras, QR Codes e contratos | 90–95% |

## Starter Executável Local

Abra [`starter/pdf-to-jpg-minimal.html`](./starter/pdf-to-jpg-minimal.html) em qualquer navegador moderno para testar a renderização local com fundo branco sólido (`#FFFFFF`) e limpeza `URL.revokeObjectURL()`. Para baixar todas as páginas em ZIP e usar no iPhone (Safari) ou Android (Chrome), acesse [Converter PDF para JPG Grátis — ConvertNeat](https://convertneat.com/pt-BR?utm_source=github.com).

## Licença

[MIT](./LICENSE)
