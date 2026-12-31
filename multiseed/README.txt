Reproducible image-ID split lists (Supplementary Material)
============================================================

Datasets and pools:
  ISIC2017: all 2,000 official training images (source: isic2017_manifest.csv)
  ISIC2018: 2,594 official training + 100 official validation = 2,694 images (source: isic2018_manifest.csv)

Random seeds (6): 42, 43, 44, 2027, 2028, 2029

Split protocol (identical to the manuscript's standard protocol, seed varies):
  Image IDs sorted by ascending numeric ISIC identifier.
  NumPy default_rng(seed).permutation(N) [PCG64].
  ISIC2017 (N=2000): train=perm[0:1250], val=perm[1250:1400], test=perm[1400:2000] -> 1250/150/600
  ISIC2018 (N=2694): train=perm[0:1886], test=perm[1886:2694] -> 1886/808 (NO validation split)
  All splits are mutually disjoint and collectively exhaustive over the pool.

Directory layout:
  isic2017/seed<seed>/{train_ids.txt, val_ids.txt, test_ids.txt, split.json}
  isic2018/seed<seed>/{train_ids.txt, test_ids.txt, split.json}
  Each *_ids.txt contains one ISIC image ID per line.

Per-seed counts:
  isic2017 (pool=2000):
    seed 42: train=1250, val=150, test=600
    seed 43: train=1250, val=150, test=600
    seed 44: train=1250, val=150, test=600
    seed 2027: train=1250, val=150, test=600
    seed 2028: train=1250, val=150, test=600
    seed 2029: train=1250, val=150, test=600
  isic2018 (pool=2694):
    seed 42: train=1886, test=808
    seed 43: train=1886, test=808
    seed 44: train=1886, test=808
    seed 2027: train=1886, test=808
    seed 2028: train=1886, test=808
    seed 2029: train=1886, test=808

These splits are coordinated with the six-seed statistical analysis in Section 4.5
and the image-ID lists described in Response R1-1 / Dataset and Experimental Setup.