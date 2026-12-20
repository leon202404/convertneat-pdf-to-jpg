# ConvertNeat — Guía y Starter Local para Convertir PDF a JPG sin Subir Archivos

[English](./README.md) | [日本語](./README.ja.md) | [Português (BR)](./README.pt-BR.md) | **Español**

Repositorio MIT ligero con un ejemplo mínimo ejecutable basado en Mozilla PDF.js ([`starter/pdf-to-jpg-minimal.html`](./starter/pdf-to-jpg-minimal.html)) y tabla de referencia DPI para convertir PDF a JPG 100% en tu navegador con **[ConvertNeat](https://convertneat.com/es?utm_source=github.com)**.

## Por qué importa la conversión local (0 bytes subidos)

Contratos, facturas y documentos personales (INE, DNI o CURP) no deberían enviarse a servidores de terceros. **[ConvertNeat (Español)](https://convertneat.com/es?utm_source=github.com)** ejecuta **Mozilla PDF.js + HTML5 Canvas + JSZip** directamente en tu navegador: gratis, sin registro, sin marcas de agua, sin cuotas diarias y funcional incluso sin conexión tras cargar la página.

> **Prueba en 5 segundos**: tras cargar la página, desconecta el Wi-Fi o abre `F12 → Red (Network)` antes de seleccionar tu PDF para verificar que no existe ninguna petición de subida.

## Tabla de Referencia DPI (A4)

| Resolución | Tamaño (A4) | Uso Recomendado | Calidad JPG |
| :--- | :---: | :--- | :---: |
| **150 DPI** | `1240 × 1754 px` | Pantalla, WhatsApp y entregas ligeras | 85–88% |
| **200 DPI** | `1654 × 2338 px` | Trámites y documentos con texto pequeño | 88% |
| **300 DPI** | `2480 × 3508 px` | Impresión, códigos QR, firmas y contratos | 90–95% |

## Starter Mínimo Ejecutable

Abre [`starter/pdf-to-jpg-minimal.html`](./starter/pdf-to-jpg-minimal.html) en tu navegador para probar el renderizado cliente con fondo blanco `#FFFFFF` y liberación `URL.revokeObjectURL()`. Para la versión completa con descarga ZIP y soporte móvil (Safari iPhone / Chrome Android), visita [Convertir PDF a JPG Gratis — ConvertNeat](https://convertneat.com/es?utm_source=github.com).

## Licencia

[MIT](./LICENSE)
