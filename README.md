# quran-models

Recitation recognition model files used by [QuranVerce](https://github.com/hamz-collab/quran),
served from `raw.githubusercontent.com` so the browser can download them. Unmodified copies of the
original files.

## Tilawa 3 (`v6/`)

Copied from `https://tilawa.dev/v6/`, with the same folders. Used by the current version.

| File | What it is |
|---|---|
| `v6/models/tilawa-v6-lite-int8/2/model.onnx` | Streaming recognizer |
| `v6/models/tilawa-v6-lite-int8/2/manifest.json` | Its description |
| `v6/models/tilawa-v6-verifier-int8/2/verifier.onnx` | Mistake verifier |
| `v6/reference/ref-v6-45.json` | Quran text as phonemes, from the [Tanzil](https://tanzil.net) Uthmani text (CC-BY-3.0) |

By [yazinsai/tilawa](https://github.com/yazinsai/tilawa). The models are MIT licensed, see
[v6/LICENSE](v6/LICENSE); the training data and other sources are credited in [v6/NOTICE.md](v6/NOTICE.md).

## Tilawa 0.4 (top folder)

Used by older versions of the site. Keep them until no deployed version needs them.

| File | Source |
|---|---|
| `zipformer_a0w_ep1_a05.int8.onnx` | [yazinsai/tilawa](https://github.com/yazinsai/tilawa) release `zipformer-a0w-ep1-a0.5` |
| `zipformer_quran.json` | [yazinsai/tilawa](https://github.com/yazinsai/tilawa) release `v0.3.0` |

These two files are licensed under NPL-1.2 (non-commercial), see [LICENSE](LICENSE).
