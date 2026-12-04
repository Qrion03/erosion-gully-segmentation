# Dataset card — 256 x 256 gully blocks with DEM

## What this is

A tiled, supervised dataset derived from GF-2 (Gaofen-2) PMS imagery over the black-soil
region southeast of Changchun, Jilin Province, China. Every sample is a 256 x 256 pixel
block with three co-registered files:

| file | bands | dtype | dtype note |
|------|------:|-------|------------|
| `image_blocks/block_x*.tif` | 4 | `int16` | blue, green, red, near-infrared |
| `mask_blocks/block_x*.tif`  | 1 | `uint8` | binary, `1` = gully, `0` = background |
| `dem_blocks/block_x*.tif`   | 1 | `int16` | elevation, `-9999` nodata |

All layers share the same grid: 1 m pixel, EPSG:32651 (WGS 84 / UTM zone 51N). The file
name records the block's top-left offset in the source mosaic pixel grid
(`block_x<x>_y<y>.tif`), so neighbouring blocks can be re-assembled without extra metadata.

## Contents

3,509 blocks, 10,527 files:

| split | blocks | image | mask | dem |
|-------|-------:|------:|-----:|----:|
| train | 2,105 | 2,105 | 2,105 | 2,105 |
| val   |   701 | 701 | 701 | 701 |
| test  |   703 | 703 | 703 | 703 |

The partition is scene-level: blocks cut from the same GF-2 scene never appear in two
splits, so the test set measures generalisation to unseen scenes rather than to unseen
windows.

## Download

`gully256_with_dem.zip` is attached to the repository's Releases page.

```
sha256  5348fa8c99e5c75a58f4fa061d3b9cc8e98f1d5c21761c464110485579216188
size    1,394 MB (1,393,955,363 bytes)
```

Unzip at the repository root:

```
with_dem/
  train/image_blocks/  train/mask_blocks/  train/dem_blocks/
  val/...
  test/...
```

`data/manifests/with_dem_files.csv` lists every file with its byte size, so a downloaded
copy can be verified without unzipping.

## Preprocessing

1. Orthorectified GF-2 PMS products are mosaicked onto the common 1 m UTM 51N grid.
2. The mosaic is cut into 256 x 256 blocks on a regular grid aligned with the mapped gully
   inventory; every block in the curated set intersects at least one mapped gully
   (median gully-pixel share about 0.9 %, maximum about 26 %).
3. Reference masks are rasterised from the manually interpreted gully inventory of the
   same imagery, then split into connected components for the object-level analysis.
4. DEM tiles are resampled from Copernicus GLO-30 to the same 1 m grid; terrain derivatives
   (slope, aspect, curvature, etc.) are **not** stored — they are derived from the DEM tile
   at training time, which keeps the archive small.

Pixel values are stored as delivered by the sensor (no stretch or per-tile normalisation
baked in). The 2nd–98th percentile stretch applied to the four optical bands is a runtime
preprocessing step and is not part of the archive.

## Intended use and limits

* Designed for binary gully segmentation, width-stratified evaluation and uncertainty
  diagnostics — not for sub-metre mapping: at 1 m ground sampling distance, gullies narrower
  than about 2 pixels are represented by a handful of pixels and their apparent width is
  quantised.
* The blocks are de-referenced to a regular grid and carry no scene identifiers; they cannot
  be used to recover the original GF-2 scenes.
* GF-2 imagery itself is licensed and is not redistributed. See the repository README for
  the data-availability statement.
