# 2026-UAV_Training

## UAV Photo Trajectories

Comparison of UAV photo locations extracted from embedded EXIF GPS metadata.

| Mission 01 — RTK | Emulate 03 — CA |
|:---:|:---:|
| ![Mission 01 RTK photo trajectories](Mission01_RTK_filtered/photos_gps.png) | ![Emulate 03 CA photo trajectories](Emulate03_CA_filtered/photos_gps.png) |
| [View RTK plot](Mission01_RTK_filtered/photos_gps.png) | [View CA plot](Emulate03_CA_filtered/photos_gps.png) |


## Constraining the Photogrammetric Block

### 1. Exposure Station Constraints (GNSS-Assisted Georeferencing)

Apply appropriate positional accuracy constraints to the camera 
exposure stations during Bundle Block Adjustment (BBA).

| Georeferencing Method | Horizontal Accuracy | Vertical Accuracy | Input File |
|---|---:|---:|---|
| Conventional GNSS-geotagged imagery | 10 m | 20 m | [geo_CA.txt](https://github.com/phisan-chula/2026-UAV_Training/blob/24c0e1c4a335feea4756386fda322f6b7d17c85d/geo_CA.txt) |
| RTK-enabled imagery | 10 cm | 20 cm | [geo_RTK.txt](https://github.com/phisan-chula/2026-UAV_Training/blob/24c0e1c4a335feea4756386fda322f6b7d17c85d/geo_RTK.txt) |

> [!IMPORTANT]
> Rename the selected geolocation file to `geo.txt` before processing.

### 2. Ground Control Constraints (Indirect Georeferencing)

To constrain the photogrammetric block to the ground reference 
coordinate system, incorporate accurately surveyed Ground Control 
Points (GCPs) into the Bundle Block Adjustment.

Use the following ground control file:

- [gcp_list.txt](https://github.com/phisan-chula/2026-UAV_Training/blob/24c0e1c4a335feea4756386fda322f6b7d17c85d/gcp_list.txt)

### 3. Combined Constraints

Both exposure station constraints and ground control constraints 
can be applied simultaneously in GNSS-assisted Bundle Block Adjustment.

> [!NOTE]
> The assigned positional accuracies determine the relative weights 
> of the exposure station observations in the adjustment.

### 4. Remarks
In standard WebODM/OpenDroneMap (ODM), gcp_list.txt does not provide
documented fields for assigning individual GCP positional accuracy 
or observation weights, unlike geo.txt, which supports horizontal 
and vertical accuracy.

