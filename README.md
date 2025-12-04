# Shoreline Extraction Using Landsat 9 & Sentinel-2 NDWI for a Custom ROI
## Overview
This repository presents a workflow for extracting shoreline boundaries from both Landsat 9 (Collection 2 Level-2) and Sentinel-2 SR imagery using Google Earth Engine (GEE), xarray-ee, and Python scientific libraries. The analysis is carried out for a user-defined Region of Interest (ROI) selected using geemap, enabling flexible and reproducible shoreline detection anywhere in the world.

Shoreline mapping is critical for monitoring coastal change, erosion–accretion dynamics, lagoon health, and land–water interaction. By leveraging the Normalized Difference Water Index (NDWI) and morphological operations (erosion), this workflow produces a clean binary water mask and extracts the shoreline boundary with sub-pixel precision.

This method is especially useful for regions lacking ground surveys, and for environmental monitoring, coastal planning, and hydrological studies.

## Study Area
A custom ROI was interactively digitized using the geemap drawing tool inside a Python notebook. All Landsat 9 and Sentinel-2 imagery was filtered and clipped to this ROI.

## Datasets Used
1. Landsat 9 Collection 2 Level-2
- Dataset: LANDSAT/LC09/C02/T1_L2
- Surface reflectance bands used:
    1. SR_B3 (Green)
    2. SR_B5 (NIR)
- Used for: NDWI-based water detection

2. Sentinel-2 Surface Reflectance (Harmonized)
- Dataset: COPERNICUS/S2_SR_HARMONIZED
- Bands used:
    1. B3 (Green)
    2. B8 (NIR)
- Used for: Second water mask and shoreline comparison# Shoreline-Extraction

## Tools & Libraries
| Tool / Library                | Purpose                                                |
| ----------------------------- | ------------------------------------------------------ |
| **Google Earth Engine (GEE)** | Accessing, filtering, and processing satellite imagery |
| **geemap**                    | Interactive map, ROI drawing, visualization            |
| **xarray-ee**                 | Converting GEE outputs directly into xarray datasets   |
| **xarray**                    | Data handling, masking, merging satellite arrays       |
| **numpy**                     | Numerical operations                                   |
| **matplotlib**                | Plotting                                               |
| **scipy.ndimage**             | Binary erosion to extract shoreline boundaries         |

### 1. Landsat 9 Water Mask - Binary water mask derived from Landsat 9 NDWI (NDWI > 0). White pixels represent water, black pixels represent land. The mask highlights major water bodies clearly across the ROI.
<img width="571" height="438" alt="image" src="https://github.com/user-attachments/assets/56d70c85-7e31-444a-b642-9f3b0e6da245" />


### 2. Landsat 9 NDWI Map - NDWI composite generated using Landsat 9 SR_B3 and SR_B5 bands. Higher NDWI values indicate stronger water presence, enabling precise water–land separation.
<img width="583" height="432" alt="image" src="https://github.com/user-attachments/assets/ed51ebf7-b217-4ac9-a5f0-54e2c13998e5" />


### 3. Landsat 9 Shoreline Extraction - Extracted shoreline using binary erosion (7×7 kernel) applied to the water mask. The resulting edges represent the land–water boundary for the Landsat 9 dataset.
<img width="551" height="438" alt="image" src="https://github.com/user-attachments/assets/3adeb152-8186-4deb-879a-af27c21000a2" />


### 4. Sentinel-2 Water Mask - Binary water mask generated via Sentinel-2 median NDWI composite (NDWI > 0). Finer spatial resolution (10 m) provides more detailed water features.
<img width="571" height="438" alt="image" src="https://github.com/user-attachments/assets/73ffcbeb-4f1f-48e2-93a1-e6dfb74a55e5" />


### 5. Sentinel-2 NDWI Map - Sentinel-2 NDWI visualization showing water bodies with clear spectral separation. Higher NDWI values highlight lagoon areas and connected waterways.
<img width="583" height="432" alt="image" src="https://github.com/user-attachments/assets/9c020517-4ec1-4528-b6cc-8869617c5a13" />


### 6. Sentinel-2 Shoreline Map - Shoreline boundary extracted using an 11×11 binary erosion kernel. Sentinel-2’s higher resolution reveals a more refined and detailed shoreline structure.
<img width="551" height="438" alt="image" src="https://github.com/user-attachments/assets/c2c23200-02f4-457e-9856-664b692b7ec5" />


## Notes
1. NDWI threshold (NDWI > 0) works well for most areas but can be adjusted depending on local water conditions.
2. Binary erosion kernel size controls shoreline thickness:
  - Larger kernel → thinner, sharper shoreline
  - Smaller kernel → thicker, smoother boundary
3. All scale values are adjusted to match native dataset resolution.
4. Median composites are used to suppress cloud and noise effects.
5. Cloud filtering was applied using:
  - Landsat 9: CLOUD_COVER < 10%
  - Sentinel-2: CLOUDY_PIXEL_PERCENTAGE < 10%
