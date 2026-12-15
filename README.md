# docspec.github.io

Serves <https://docspec.github.io>: the [DocSpec WASM demo](https://github.com/docspec/wasm-demo),
which imports DOCX, ODT, Markdown and HTML files into a BlockNote editor in the browser.

This repository holds no site source. Its deploy workflow downloads the built site from a pinned
[wasm-demo release](https://github.com/docspec/wasm-demo/releases) and publishes it to GitHub Pages.

## Publish a new demo version

Change `WASM_DEMO_VERSION` in `.github/workflows/deploy.yml` to the new wasm-demo release tag and
merge to `main`.
