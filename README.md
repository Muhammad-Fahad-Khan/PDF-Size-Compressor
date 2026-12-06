# PDF Size Compressor

A free, open-source tool that compresses a PDF to the exact size you need, like 200 KB or 1 MB. It runs entirely in your browser: your file is never uploaded anywhere.

Handy when a job, visa or university form says "file must be under 250 KB".

## How to use

1. Open `index.html` in any modern browser (or the hosted page, see below).
2. Drop in your PDF.
3. Pick a size and a quality option, then press **Compress PDF**.
4. Check the before/after preview and press **Download PDF**.

### Quality options

| Option | What it does | Best for |
|---|---|---|
| **Color** (default) | Saves each page as an image and finds the best resolution and quality that fit your size. | Most documents, photos, charts |
| **Black & white** | Turns pages into pure black and white (1-bit) at the highest resolution that fits, up to 300 DPI. Small text stays sharp at a fraction of the size. Colors and photos turn black and white. | Forms, challans, letters, text scans |
| **No quality loss** | Only tidies the file's structure. Text stays selectable. | When you need searchable text and only a small saving |

With Color and Black & white, text in the result can no longer be selected or searched.

## Privacy

Everything happens on your device using [pdf.js](https://mozilla.github.io/pdf.js/) and [pdf-lib](https://pdf-lib.js.org/). The page loads those two libraries from a CDN, and that is its only network use. No analytics, no accounts, no uploads.

## Host it yourself for free (GitHub Pages)

1. Fork or push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Under **Source**, pick **Deploy from a branch**, choose `main` and `/ (root)`, then save.
4. After a minute your tool is live at `https://<your-username>.github.io/PDF-Size-Compressor/`.

## Run locally

No build step and nothing to install. Open `index.html` directly, or serve the folder:

```bash
python -m http.server 8000
# then open http://localhost:8000
```

## Contributing

Issues and pull requests are welcome. The whole app is one file, `index.html`: styles in the `<style>` block, logic in the `<script>` block.

Ideas that would help:
- Support for password-protected PDFs
- Processing in a Web Worker so very large files don't freeze the page
- Translations

## Limitations

- Password-protected PDFs can't be opened yet.
- Very large PDFs (hundreds of pages) use a lot of memory, because pages are rendered in the browser.

## Author and contact

Made by **Muhammad Fahad Khan (MFK)**. Questions, bug reports or ideas to make this better are welcome:

- Email: [mfahadkhan.me@gmail.com](mailto:mfahadkhan.me@gmail.com) or [mfahadkhan.me@outlook.com](mailto:mfahadkhan.me@outlook.com)
- LinkedIn: [muhammad-fahad-khan-mfk](https://www.linkedin.com/in/muhammad-fahad-khan-mfk/)
- Portfolio: [the-mfk.tech](https://the-mfk.tech)

## License

[MIT](LICENSE) © 2026 Muhammad Fahad Khan (MFK)
