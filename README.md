# Reading Short Strings from Equipment Labels — an OpenCV & NumPy Pipeline

A complete OCR-style pipeline built from scratch with NumPy/OpenCV primitives: from a noisy photograph of an equipment label to a recognized text string — image cleaning, binarization, segmentation, template matching, and character/string recognition, plus controlled ablation experiments.

*Course project — Hamedan University of Technology, Fall 1405 (2026–27). Instructor: Dr. Mehdi Seifipour · Designed by: Parham Heydarian, Sepehr Jamali · Edited by: Amir Mirzaei Movahed.*

## Pipeline stages

| Stage | Task |
|---|---|
| A1 | Inspect the 20 label images (`data/inputs`), map corruption types from `data/corruption.json` / `data/manifest.csv` |
| A2 | Denoising: median / Gaussian / morphological filtering, parameter sweeps per corruption type |
| A3 | Binarization: Otsu vs. manual thresholds, mask quality checks against reference masks |
| B1 | Segmentation — three strategies compared: connected components, vertical projection, morphological opening |
| B2 | Character recognition on `data/mapset` templates with **normalized cross-correlation (NCC)** implemented by hand |
| B3 | String assembly: character results → full label strings, scored against `data/evaluation/labels.csv` |
| C  | Diagnostic part 2 (`data/diagnostic_part2`) + control experiments (oracle & reference-mask predictions) |
| D  | Final comparison of the three segmentation paths (baseline / A / B) |

## Sample inputs & outputs

- **Input:** 20 grayscale label crops in `data/inputs/` (with originals in `data/original/` and source regions in `data/source_regions/`), character templates in `data/mapset/`, evaluation data in `data/evaluation/`.
- **Output:** `outputs/` contains the produced tables (e.g. `string_predictions.csv`, `string_results.csv`, `segmentation_eval.csv`, `three_paths_metrics.csv`, `character_results.csv`) and per-path overlay images in `outputs/pathA/`, `outputs/pathB/`, `outputs/pathbaseline/`.

The notebook is committed **executed**, so all figures/prints are visible without re-running.

## Project structure

```
├── label_text_extraction.ipynb      # executed notebook (the whole pipeline + analysis)
├── data/             # inputs, templates, evaluation sets, manifests
├── outputs/          # generated tables & overlay images
├── requirements.txt
├── LICENSE
└── README.md
```

## How to run

```bash
pip install -r requirements.txt
jupyter notebook label_text_extraction.ipynb
```

Run all cells top-to-bottom. Evaluation data are used for scoring only — never for prediction.

## License

[MIT](LICENSE)
