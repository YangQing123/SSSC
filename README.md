# ISIC2017 / ISIC2018 Six-Seed Reproducible Splits

Image-ID train / validation / test split lists used for the multi-seed experiments in the
SDRF-VMamba skin-lesion segmentation study. This repository contains **only the split
lists (image IDs)**; the original ISIC images and ground-truth masks must be downloaded
from the official ISIC archives and matched by image ID.

## Dataset pools

| Dataset | Pool | Source manifest | Splits |
| --- | ---: | --- | --- |
| ISIC2017 | 2,000 | `isic2017_manifest.csv` (all 2,000 official training images) | train 1,250 / val 150 / test 600 |
| ISIC2018 | 2,694 | `isic2018_manifest.csv` (2,594 official training + 100 official validation) | train 1,886 / test 808 (no validation split) |

## Random seeds

Six seeds: **42, 43, 44, 2027, 2028, 2029** (12 split sets in total).

## Split protocol

1. Sort all image IDs in the pool by ascending numeric ISIC identifier.
2. Generate a permutation with `numpy.random.default_rng(seed).permutation(N)` (PCG64).
3. Slice the permutation:
   - **ISIC2017 (N = 2000):** `train = perm[0:1250]`, `val = perm[1250:1400]`, `test = perm[1400:2000]`
   - **ISIC2018 (N = 2694):** `train = perm[0:1886]`, `test = perm[1886:2694]`
4. All splits are mutually disjoint and collectively exhaustive over their pool.

## Directory layout

```text
multiseed/
├── README.txt                 # Original split specification
├── summary.json               # Per-dataset, per-seed split counts
├── isic2017/
│   └── seed<seed>/
│       ├── train_ids.txt      # 1,250 ISIC image IDs, one per line
│       ├── val_ids.txt        # 150 ISIC image IDs, one per line
│       ├── test_ids.txt       # 600 ISIC image IDs, one per line
│       └── split.json         # Counts and metadata
└── isic2018/
    └── seed<seed>/
        ├── train_ids.txt      # 1,886 ISIC image IDs, one per line
        ├── test_ids.txt       # 808 ISIC image IDs, one per line
        └── split.json         # Counts and metadata
```

Each `seed<seed>` directory corresponds to one of the six seeds above.

## Usage

```python
from pathlib import Path

root = Path("multiseed/isic2017/seed42")
train_ids = (root / "train_ids.txt").read_text().splitlines()
val_ids = (root / "val_ids.txt").read_text().splitlines()
test_ids = (root / "test_ids.txt").read_text().splitlines()

assert set(train_ids).isdisjoint(val_ids)
assert set(train_ids).isdisjoint(test_ids)
assert set(val_ids).isdisjoint(test_ids)
assert len(train_ids) + len(val_ids) + len(test_ids) == 2000
```

## Notes

- These splits reproduce the six-seed statistical analysis in Section 4.5 of the manuscript
  and the image-ID lists described in Response R1-1 (Dataset and Experimental Setup).
- The split files are provided for reproducibility only; ISIC image copyright remains with
  the respective dataset providers (ISIC Archive / ISIC Challenge).
