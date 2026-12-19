# Sample data

This folder holds the small sample datasets bundled with WPDB Spatial Engine. The plugin and the test suite both read from here, so it is the single copy of the sample data. Everything here covers the Buriganga–Turag and Shitalakhya rivers in Dhaka, Bangladesh, and the whole folder is about 220 KB.

All files use geographic coordinates on WGS 84 (EPSG:4326, longitude/latitude in decimal degrees). Lengths and distances below were measured in WGS 84 / UTM zone 46N (EPSG:32646).

## Files at a glance

| File | Type | Contents | Used by |
|---|---|---|---|
| `buriganga_centerline.geojson` | Vector, 1 LineString | Buriganga–Turag River centerline, about 31.1 km | Corridor engine (Tier 1), tests |
| `buriganga_stations.csv` | Table, 9 rows | Station coordinates snapped to the Buriganga centerline | Corridor engine (Tier 1), tests |
| `buriganga_stations.geojson` | Vector, 9 Points | The same 9 stations as points | Viewing in QGIS (not read by the plugin code) |
| `shitalakhya_centerline.geojson` | Vector, 1 LineString | Shitalakhya River centerline, about 52.2 km | Corridor engine (Tier 1) |
| `shitalakhya_stations.csv` | Table, 4 rows | Station coordinates snapped to the Shitalakhya centerline | Corridor engine (Tier 1) |
| `sample_dhaka_11_stations.csv` | Table, 11 rows | Benchmark table of pre-extracted water and built-up fractions | Tabular Bias Auditor (Tier 2), tests |
| `sample_water_mask_jrc.tif` | Raster, 168 x 168 | Binary water mask | Standalone example (not read by the plugin code or tests) |
| `sample_landcover_dw.tif` | Raster, 168 x 168 | Land cover classes | Standalone example (not read by the plugin code or tests) |

## Vector layers

### `buriganga_centerline.geojson`

- **Geometry:** 1 LineString, 893 vertices, about 31.15 km long.
- **CRS:** none declared in the file. GeoJSON (RFC 7946) defaults to WGS 84 longitude/latitude (EPSG:4326).
- **Extent (lon/lat):** 90.32017, 23.63993 to 90.47135, 23.80351.
- **Attributes:**

| Field | Value | Meaning |
|---|---|---|
| `source` | `JRC GSW1_4 automated skeleton extraction` | Derived from JRC Global Surface Water v1.4 |
| `vertex_count` | 893 | Number of vertices in the line |
| `jrc_threshold_main` | 50 | Water occurrence threshold (%) used for the main channel |
| `jrc_threshold_upstream` | 20 | Water occurrence threshold (%) used for the upstream trace |
| `upstream_status` | `OK` | Status of the upstream trace |
| `upstream_traced_m` | 2675.9 | Length of the upstream trace, in meters |
| `upstream_vertex_count` | 97 | Vertices in the upstream trace |

### `shitalakhya_centerline.geojson`

- **Geometry:** 1 LineString, 1,534 vertices, about 52.25 km long.
- **CRS:** none declared in the file (GeoJSON default, EPSG:4326).
- **Extent (lon/lat):** 90.50019, 23.61918 to 90.61607, 23.93584.
- **Attributes:** `name` = `Shitalakhya Centerline`.

### `buriganga_stations.geojson`

- **Geometry:** 9 Points. Each point is the station's original position (the same values as `latitude` / `longitude` in `buriganga_stations.csv`), not the snapped position.
- **CRS:** declared as `urn:ogc:def:crs:OGC:1.3:CRS84` (WGS 84, longitude/latitude order).
- **Attributes:** `station_id`, `snap_dist_m` (distance from the original station to the centerline, meters), `along_chan_m` (distance along the centerline from its start, meters).

## Station tables

All coordinates are WGS 84 decimal degrees.

### `buriganga_stations.csv` (9 stations)

| Column | Meaning |
|---|---|
| `station_id` | Station name |
| `latitude`, `longitude` | Original station position |
| `snapped_lat`, `snapped_lon` | Position snapped to the Buriganga centerline |
| `snap_distance_m` | Distance from the original position to the centerline, meters |
| `along_channel_m` | Distance along the centerline from its start, meters |
| `along_channel_frac` | `along_channel_m` as a fraction of the centerline length (0 to 1) |

### `shitalakhya_stations.csv` (4 stations)

Same meaning as above, with different column names for the coordinates: `lat_orig`, `lon_orig` (original position) and `lat_snapped`, `lon_snapped` (snapped position).

### `sample_dhaka_11_stations.csv` (11 stations)

A benchmark table for the Tabular Bias Auditor. It has 7 Buriganga stations (all of those in `buriganga_stations.csv` except `MOHAMMADPUR` and `PAGLA`) and the 4 Shitalakhya stations.

| Column | Meaning |
|---|---|
| `station_id` | Station name |
| `river_system` | `Buriganga` or `Shitalakhya` |
| `latitude`, `longitude` | Station position |
| `water_fraction_pct` | Share of the buffer that is water, % |
| `naive_built_pct` | Built-up share of the whole buffer, water included, % |
| `nonwater_built_pct` | Built-up share of the non-water part of the buffer, % |
| `observed_bias_pp` | `naive_built_pct` minus `nonwater_built_pct` (computed before rounding), percentage points |
| `predicted_bias_pp` | Bias predicted by the WPDB identity, minus `water_fraction_pct` times `nonwater_built_pct` / 100, percentage points |
| `residual_pp` | Absolute difference between observed and predicted bias, percentage points (the 0.01 values come from rounding) |

## Rasters

Both rasters are 168 x 168 pixel cutouts centered on Hazaribagh station (23.726392°N, 90.357232°E) on the Buriganga River, exported from Google Earth Engine. They share the same grid, so they line up pixel for pixel.

| Property | Value |
|---|---|
| Format | GeoTIFF, 1 band, `uint8`, deflate compression |
| CRS | WGS 84 (EPSG:4326) |
| Size | 168 x 168 pixels (28,224 pixels) |
| Pixel size | 0.0000898315° (10 m north–south, about 9.2 m east–west at this latitude) |
| Extent (lon/lat) | 90.349677, 23.718847 to 90.364768, 23.733939 |
| Ground footprint | about 1.54 km east–west by 1.68 km north–south, on the Buriganga River |
| NoData value | 0 as declared (unintended; every pixel is valid, see #5) |

### `sample_water_mask_jrc.tif`

| Value | Meaning | Pixels | Share |
|---|---|---|---|
| 1 | Water | 10,995 | 39.0% |
| 0 | Not water | 17,229 | 61.0% |

**Source:** JRC Global Surface Water v1.4 (`JRC/GSW1_4/GlobalSurfaceWater`, `occurrence` band, 1984–2021).

### `sample_landcover_dw.tif`

**Source:** Google Dynamic World V1 (`GOOGLE/DYNAMICWORLD/V1`, `label` band), a modal composite of 2021-01-01 to 2023-12-31 at 10 m. Values follow the Dynamic World `label` classes.

| Value | Class | Pixels | Share |
|---|---|---|---|
| 0 | Water | 7,792 | 27.6% |
| 1 | Trees | 861 | 3.1% |
| 2 | Grass | 0 | 0% |
| 3 | Flooded vegetation | 66 | 0.2% |
| 4 | Crops | 189 | 0.7% |
| 5 | Shrub and scrub | 658 | 2.3% |
| 6 | Built | 18,645 | 66.1% |
| 7 | Bare | 13 | 0.05% |
| 8 | Snow and ice | 0 | 0% |

**Note on NoData:** both files currently declare NoData = 0, but every pixel is real data: 0 means not water in the JRC mask and water in the Dynamic World layer. The NoData flag is unintended (an artifact of Google Earth Engine's default `uint8` GeoTIFF export) and is tracked in #5. Until it is fixed, software that honors the flag, including QGIS styling and `rasterio` masking, will treat those pixels as missing.

## Loading the samples in QGIS

1. Drag the `.geojson` and `.tif` files onto the QGIS map canvas.
2. For the station CSVs, use **Layer > Add Layer > Add Delimited Text Layer**, pick the longitude and latitude columns, and set the CRS to EPSG:4326.
3. Check a layer's CRS, extent and size under **Layer Properties > Information**.
