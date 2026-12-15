# Model setup for Writing Lens V2

The website is designed to load the model only from the `assets` directory in this repository. It does not fetch model files from Hugging Face at runtime.

The upstream ProseGuard-ML browser package is documented here:
https://huggingface.co/ElderRyan/proseguard/tree/main/ml

Copy these files into the matching paths:

| Upstream file | Destination in this project |
|---|---|
| `ml/wasm-loader.js` | `assets/wasm-loader.js` |
| `ml/prose_guard_wasm.wasm` | `assets/prose_guard_wasm.wasm` |
| `ml/weights/ml_tables.bin` | `assets/weights/ml_tables.bin` |
| `ml/weights/gbdt_forest.bin` | `assets/weights/gbdt_forest.bin` |

Expected total model package is approximately 1.2 MB, excluding the loader script. Check actual sizes and hashes against the upstream repository when copying. Keep the directory and filenames unchanged.

The project is not ready for live analysis until all four files are present. The interface will show “Model files missing” and will keep the Analyse button disabled if the loader is absent.
