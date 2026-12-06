# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Static single-file HTML/CSS/JS (`index.html`), no build step, no CSS framework. Runtime libraries from CDN: pdf-lib 1.17.1 and pdf.js 3.11.174. Hostable on GitHub Pages.

## Users

Everyone: anyone who needs a PDF to be smaller, most often to get under a size limit on an upload form or email. No specific audience; many are not technical.

## Product Purpose

Compress a PDF to a size the user chooses (KB or MB), entirely in the browser. Success: the user drops a file, picks a size, and downloads a file that fits, without reading instructions.

## Positioning

Free and open source (MIT). Files never leave the device: no upload, no account, no watermark. Targets an exact size limit rather than a vague "low/medium/high".

## Capabilities and Constraints

- Three modes: color (rasterizes pages, searches DPI and JPEG quality to fit), black & white (1-bit Flate pages at the highest DPI that fits, up to 300; keeps small text sharp where JPEG cannot), lossless (repacks structure only, keeps text selectable).
- Raster modes turn pages into images: text is no longer selectable or searchable. Users must be told.
- Strict ceiling aims at ~98.5% of the target; metadata stripping is optional.
- Password-protected PDFs cannot be opened.
- Needs network on first load for CDN libraries.

## Brand Commitments

Author credit "by MFK" (Muhammad Fahad Khan). Repo: github.com/Muhammad-Fahad-Khan/PDF-Size-Compressor.

## Evidence on Hand

No testimonials, usage numbers or benchmarks exist. Do not invent any.

## Product Principles

1. One obvious path: file, size, download. Everything else is optional and hidden until asked for.
2. Plain words, no jargon (no "DPI", "telemetry", "binary search" in the main flow).
3. Be honest about trade-offs: say when the target cannot be reached or text becomes an image.
4. Privacy is the default and is stated once, plainly.
