# Canon Colabs — CREATE SOMETHING

Reproducible Google Colab notebooks behind the Canon felt studies, Blood WebAssembly renderers, NVIDIA OptiX experiments, and Substrate launch posters.

Every notebook in this repository is self-contained: no Google Drive mounts, no private uploads, and no external 3D asset packs required.

| Notebook | Runtime | What it recreates | Open in Colab |
|---|---|---|---|
| [OptiX-200-Diagnostic.ipynb](OptiX-200-Diagnostic.ipynb) | NVIDIA GPU (T4 / L4 / A100) | Compiles our custom CUDA + OptiX 8.0 renderer in Colab, traces a 20 × 10 grid of 200 gold triangles, and asserts all 200 connected components. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/createsomethingtoday/canon-colabs/blob/main/OptiX-200-Diagnostic.ipynb) |
| [Canon-Relay-200.ipynb](Canon-Relay-200.ipynb) | NVIDIA GPU (T4 / L4 / A100) | Runs 13 lines of [Blood](https://blood-lang.org/) (`0.0.25`) compiled to WebAssembly to generate 24,000 poses (`120 frames × 200 Canons`), then renders the ash-workbench wave in Blender Cycles. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/createsomethingtoday/canon-colabs/blob/main/Canon-Relay-200.ipynb) |
| [Substrate-Posters-Blood.ipynb](Substrate-Posters-Blood.ipynb) | NVIDIA GPU (T4 / L4) | Compiles our procedural Blood (`0.0.23`) scene generator (`4,098,256` 3D wool hair curves, `628,720` triangles, zero external 3D models) and path-traces the three Substrate launch posters (*The Heist*, *The Monolith*, *Abbey Road*) in Blender Cycles. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/createsomethingtoday/canon-colabs/blob/main/Substrate-Posters-Blood.ipynb) |
| [Who-Promised-Friday-4K.ipynb](Who-Promised-Friday-4K.ipynb) | Free CPU runtime | Runs the Blood-compiled WebAssembly 4K CPU raytracer (`scene.wasm` + `macro.rgb`) for the 18-second opening film of [Orca from A to Z](https://learn.createsomething.space/paths/orca), verifies a 11,520-pixel deterministic SHA-256 hash, and renders any of the 432 frames at `3840 × 2880`. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/createsomethingtoday/canon-colabs/blob/main/Who-Promised-Friday-4K.ipynb) |

## Related live studies

- [Canon felt study](https://createsomething.agency/canon#felt-touch)
- [Canon macro viewer (Blood → WebAssembly)](https://canon-macro.pages.dev/)
- [Orca from A to Z — *Who Promised Friday?*](https://learn.createsomething.space/paths/orca)
