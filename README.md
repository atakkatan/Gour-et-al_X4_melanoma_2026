# Gour et al. 2026 — MRGPRX4 melanoma: Figure 3O analysis

Image-analysis code accompanying Gour et al., An Itch Receptor Drives Melanoma


## Contents

- `X4--proximity to vessels-Figure 3O.ipynb` — quantifies the proportion of
  MRGPRX4⁺, PRRX1⁺ and MRGPRX4⁺PRRX1⁺ nuclei within and outside the perivascular /
  perilymphatic neighbourhood of CD31⁺ blood vessels and PROX1⁺ lymphatics. These
  per-region percentages underlie Figure 3O.

## Input data

Single-channel 2D TIFF images (`.tif` / `.tiff`) from multiplex confocal imaging,
all placed in one folder and named:

```
<SampleID>_<regionID>_<Marker>.tif      
```

The marker suffix must be one of: `Hoechst`, `X4`, `PRRX1`, `CD31`, `PROX1`.
Regions missing any of the five markers are skipped automatically.

Set the folder path in the `image_folder` variable in the first cell.

## Analysis parameters (first cell)

| Parameter | Value |
|---|---|
| `pixel_size_um` | 0.568182 |
| `vessel_neighborhood_um` | 5.0 |
| `min_nucleus_area_um2` | 25 |
| `nuclear_dilate_um` | 2.0 |
| `min_vessel_object_um2` | 10 |
| Vesselness filter | Sato (`use_vesselness = True`) |
| MRGPRX4 / PRRX1 positivity threshold | Otsu on per-nucleus mean intensity |


## Outputs

- `bv_lv_X4_PRRX1_per_nucleus_allfields.csv` — per-nucleus table (all samples/regions)
- `bv_lv_X4_PRRX1_per_field_percentages.csv` — per-region percentages

## Plotting and statistics

This notebook performs the quantification only. The plot shown in Figure 3O, and the
paired Wilcoxon signed-rank comparison of BV/LV⁺ versus BV/LV⁻ regions reported in the
figure legend, were generated separately from
`bv_lv_X4_PRRX1_per_field_percentages.csv` (see Methods).

## Requirements

Python 3.12.12 (Jupyter / ipykernel), with: `numpy` [2.1.0], `pandas` [2.2.2],
`scikit-image` [0.25.2], `scipy` [1.14.1].

## Usage

Open the notebook in Jupyter, set `image_folder` in the first cell, and run all cells
in order.

## License

MIT (see `LICENSE`).
