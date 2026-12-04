# Erosion gully segmentation dataset and evaluation results

Processed 256 x 256 dataset and result tables for the manuscript on automatic mapping of
permanent gullies in the black-soil region of Northeast China with GF-2 imagery and DEM.

This repository holds **only the processed dataset package and the metric tables behind the
manuscript** — no raw satellite scenes, no training code, no figure artefacts.

## Repository layout

```
data/
  DATASET.md                    dataset card: structure, bands, preprocessing, checksum
  manifests/with_dem_files.csv  per-file inventory of the released dataset
results/
  evaluation_results/           per-model test-set metrics + main_table_20260916.csv
  width_stratified/             narrow / intermediate / wide stratified metrics
  uncertainty/                  diagnostic-pattern summaries behind the uncertainty figure
```

## Dataset

3,509 blocks of 256 x 256 pixels, each with a GF-2 four-band image tile, a binary
reference mask and a co-registered DEM tile — 10,527 files in total.

| split | blocks | files |
|-------|-------:|------:|
| train | 2,105  | 6,315 |
| val   |   701  | 2,103 |
| test  |   703  | 2,109 |

* Image: 4 bands (blue, green, red, near-infrared), `int16`, 1 m, EPSG:32651 (UTM 51N)
* Mask: single band, `uint8`, `{0, 1}`, 1 = gully
* DEM: single band, `int16`, 1 m grid resampled from Copernicus GLO-30, nodata `-9999`

Download `gully256_with_dem.zip` from the **Releases** page and unzip at the repository
root; it expands to `with_dem/{train,val,test}/{image_blocks,mask_blocks,dem_blocks}/`.

| item | value |
|------|-------|
| file | `gully256_with_dem.zip` |
| size | 1,393,955,363 bytes (1.39 GB) |
| sha256 | `5348fa8c99e5c75a58f4fa061d3b9cc8e98f1d5c21761c464110485579216188` |

`data/manifests/with_dem_files.csv` lists every file with its byte size, so a downloaded
copy can be verified without unzipping. See [`data/DATASET.md`](data/DATASET.md) for the
full dataset card.

## Results

`results/evaluation_results/main_table_20260916.csv` is the manuscript main table: eight
primary models (U-Net, SegNet, DeepLabV3+ and the proposed GullyFusionUNet, each with and
without DEM input) evaluated on the 703 held-out test blocks, plus the ablation variants.
`results/width_stratified/` holds the object-level, width-stratified metrics used in the
narrow / intermediate / wide analysis, and `results/uncertainty/` the spatial-region,
prediction-outcome, width-class and slope-class diagnostic summaries that support the
uncertainty figure.

## Data availability

GF-2 imagery is licensed and cannot be redistributed; only the derived 256 x 256 blocks
(tiling, mask rasterisation and DEM co-registration) are released here. The blocks are
de-referenced to a regular UTM grid and carry no scene identifiers beyond the geotransform.
Requests for the original scenes should be directed to the China Centre for Resources
Satellite Data and Application.

## 中文说明

本仓库是论文《东北黑土区侵蚀沟识别与宽度分级》的数据与结果存档：`data/` 存放数据说明
与文件清单，`results/` 存放论文各表的指标源数据。256×256 数据集（3,509 个瓦片，图像 /
掩膜 / DEM 共 10,527 个文件）作为 Release 附件 `gully256_with_dem.zip` 发布；原始 GF-2
影像因数据许可不在此仓库内。
