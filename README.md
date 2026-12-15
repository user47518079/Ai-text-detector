# Writing Lens V2 — GitHub Pages project

A static, browser-based writing analysis page. No backend, API, database, analytics, or text upload is used.

## Important status

This package contains the website and the integration point for ProseGuard-ML, but **does not contain the upstream model binaries**. They could not be retrieved in the build environment. The page deliberately disables analysis until the genuine model files are present; it does not pretend to run a model or fall back to a heuristic score.

## Add the model files

The upstream model card documents a compact WebAssembly tier:
- `ml/wasm-loader.js`
- `ml/prose_guard_wasm.wasm`
- `ml/weights/ml_tables.bin`
- `ml/weights/gbdt_forest.bin`

The model and code are published under the MIT licence by ElderRyan. Review the upstream licence and model card before deploying in an organisation.

Download those four files from:
https://huggingface.co/ElderRyan/proseguard/tree/main/ml

Place them in this project using these exact paths:

```text
assets/
  wasm-loader.js
  prose_guard_wasm.wasm
  weights/
    ml_tables.bin
    gbdt_forest.bin
```

The model loader expects the WASM and weight files to be available alongside it in this layout. Do not rename them.

## Publish with GitHub Pages

1. Create a GitHub repository, for example `writing-lens`.
2. Upload `index.html`, `assets/`, `MODEL-SETUP.md`, and this README.
3. In GitHub, open **Settings → Pages**.
4. Select **Deploy from a branch**, choose `main` and `/ (root)`, then save.
5. Open the published Pages URL. The model assets are served from the same GitHub Pages site.

No runtime requests to Hugging Face or any other third-party host are made by this page. The model files must be committed to your repository for this to remain true.

## Local testing

Opening `index.html` directly with `file://` may display the interface but browsers commonly block WebAssembly and binary asset fetches from local files. For a local model test, serve the folder over localhost (for example, `python -m http.server 8000`) and open `http://localhost:8000`. This is a local server on your own computer, not an internet service. GitHub Pages is the intended hosted deployment.

## Model and interpretation

Writing Lens displays the model's AI-associated score as a model signal, not a calibrated probability of authorship. Low scores do not prove human authorship; high scores do not prove AI use. Short text, edited text, formal workplace writing, genre differences, and newer AI systems can affect results. Do not use this tool as the sole basis for employment, academic, disciplinary, or other high-stakes decisions.

The upstream ProseGuard-ML model card describes its model architecture, evaluation and limitations:
https://huggingface.co/ElderRyan/proseguard

## Privacy

The page analyses text in the browser. It does not send the pasted text to a server or save it. The only persistent browser setting is the light/dark theme preference.

## Version 2.1 interface update

The latest `index.html` restores the softer Version 1 visual style, adds a downloadable standalone HTML report, and displays transparent sentence-level surface cues. These cues are explanatory observations only; they are not the classifier's internal feature attribution and must not be interpreted as the reason the model produced a particular score. No model binaries or setup paths have changed.
