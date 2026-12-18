# Sarmad Heritage Patterns

Sample release of the Saudi heritage pattern dataset developed for **Sarmad**, a multimodal control-guided diffusion framework for culturally aware Saudi heritage facade retrofitting.

## About the dataset

The full dataset contains 600 heritage pattern images covering six regional traditions: Najdi, Asiri, Sadu, Hijazi, Hasawi, and Eastern. The patterns were assembled through three complementary methods: generation with text-to-image models, curation of existing pattern designs followed by vectorization, and generation with a Stable Diffusion model fine-tuned with LoRA on Saudi heritage patterns. All patterns were filtered for geometric clarity, square layout, and resolution. Patterns are provided as SVG vector files and/or raster images (PNG or JPG); every SVG in this repository is accompanied by a 512 × 512 PNG preview.

Each pattern is annotated with the following fields:

| Field | Description |
|---|---|
| Image Name | File name of the pattern |
| Region | Regional tradition (Najdi, Asiri, Sadu, Hijazi, Hasawi, Eastern) |
| Color Palette | Main colors of the pattern, with hex codes |
| Motif Type | Dominant motif (for example diamonds, triangles, lines, grid) |
| Motif density | How densely the motifs fill the pattern (for example sparse, moderate, dense) |
| Complexity Level | Overall visual complexity (for example simple, medium, high) |
| Symmetry & Repetition | Symmetry and degree of repetition (for example symmetric, high repetition) |
| Description | Short free-text description |

## Contents of this repository

This repository contains a representative subset of 21 patterns.

```
samples/
├── Najdi/
├── Asiri/
├── Sadu/
├── Hijazi/
├── Hasawi/
└── Eastern/
metadata/
└── samples.csv      annotations of the sample patterns
```

| Region | Samples |
|---|---|
| Najdi | 5 |
| Asiri | 4 |
| Sadu | 6 |
| Hijazi | 3 |
| Hasawi | 2 |
| Eastern | 1 |
| **Total** | **21** |

## Access to the full dataset

The complete dataset is available from the authors upon reasonable request (contact details below).

## License

The sample patterns and metadata in this repository are released under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). The license applies to the files in this repository only.

## Citation

If you use these patterns, please cite:

```
Citation will be added after publication
```

## Authors

- Njoud Bin Mujalli (njouddfaah@gmail.com)
- Areen Alsemari (areenalsemari@gmail.com)
- Shahad Albuwardi (shahadbawardi22@gmail.com)
- Sara Althobaiti (saaar8@gmail.com)
- Nuha Aldausari (NNALDousari@pnu.edu.sa)

Princess Nourah bint Abdulrahman University, Riyadh, Saudi Arabia

