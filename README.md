# Drone Water Pollution Mapping

A Python and OpenCV Pipeline for Detecting and Mapping Water Contamination from Drone Imagery

## Overview

Drone Water Pollution Mapping is a computer-vision project that analyses aerial images of lakes, ponds, and rivers to locate contaminated surface patches. It segments the water body, flags abnormal regions inside it, estimates how much of the water surface is affected, and classifies the pollution severity as Low, Moderate, or Severe.

The pipeline works on a single image or on a whole folder of images, such as a time series of the same lake captured on different days. For every image it produces an annotated overlay, binary masks, and a CSV/JSON summary report.

The project was developed as part of a course project on Drone Technologies and Its Transformative Applications. Its goal is to show how low-cost UAV imagery and classical image processing can support environmental monitoring.

## Features

- **Image Pre-processing:** Resizes images to a standard resolution and applies Gaussian denoising before conversion to HSV colour space.
- **Water Segmentation:** Combines HSV colour thresholding, Otsu thresholding on the Value channel, and morphological cleanup to isolate the water body.
- **Hole Filling:** Fills interior gaps in the water mask so that polluted patches inside the lake still count as water surface.
- **Contamination Detection:** Flags pixels inside the water region whose colour falls outside the clean-water band (algae, sediment, discoloured discharge).
- **Texture Analysis:** Uses local variance to catch rough surface features such as foam and scum, with an absolute floor and shoreline exclusion to avoid false positives on clean water.
- **Noise Filtering:** Removes small connected components that are likely sensor or compression noise.
- **Coverage Estimation:** Calculates the percentage of the water surface that is contaminated.
- **Severity Classification:** Maps coverage to Low, Moderate, or Severe using configurable thresholds.
- **Annotated Output:** Saves overlays with the water boundary outlined, contaminated regions highlighted in red, and a banner showing coverage and severity.
- **Batch Processing:** Processes an entire folder of images and writes a combined report for tracking change over time.
- **Validation Set:** Includes a synthetic image generator that produces lake images with known contamination levels and a ground-truth file for checking detector accuracy.

## Pipeline Architecture

```text
             DRONE IMAGE
                  |
                  v
        RESIZE AND DENOISE
                  |
                  v
          HSV CONVERSION
                  |
                  v
          WATER SEGMENTATION
     (HSV threshold + Otsu + morphology)
                  |
                  v
       HOLE FILLING AND CLEANUP
                  |
                  v
      CONTAMINATION DETECTION
     (colour anomaly + texture anomaly)
                  |
                  v
          NOISE FILTERING
                  |
                  v
        COVERAGE ESTIMATION
                  |
                  v
       SEVERITY CLASSIFICATION
                  |
                  v
   OVERLAY, MASKS, CSV AND JSON REPORT
```

## Pipeline Modules

### 1. Pre-processing
Each image is resized to 800 x 600 pixels, smoothed with a Gaussian blur, and converted from BGR to HSV. Working at a fixed resolution keeps processing fast and the thresholds consistent across images.

### 2. Water Segmentation
A broad HSV range selects blue, cyan, and teal pixels. An Otsu threshold on the Value channel acts as a secondary cue, and morphological closing and opening remove speckle and small gaps. A larger closing step and contour filling then bridge polluted patches inside the lake, and tiny stray regions are discarded.

### 3. Contamination Detection
Inside the water mask, any pixel that lies outside the clean-water HSV band is treated as a candidate contaminant. A second cue measures local variance of brightness, since foam, scum, and turbid water are rougher than calm open water. The two cues are combined, and small blobs are removed.

### 4. Coverage and Severity
Coverage is the number of contaminated pixels divided by the number of water pixels. The result is classified using the thresholds below.

| Coverage of Water Surface | Severity |
|---|---|
| Below 10% | Low |
| 10% to below 35% | Moderate |
| 35% and above | Severe |

### 5. Reporting
Each image produces a water mask, a contamination mask, and an annotated overlay. A CSV and JSON report lists water pixels, contaminated pixels, coverage percentage, severity, and a timestamp for every image processed.

## Configuration

All tunable values live in the `Config` class in `water_pollution_mapping.py`. Adjust them after inspecting a few of your own images, since lighting and water colour vary between sites.

| Parameter | Purpose |
|---|---|
| `WATER_HSV_LOWER` / `WATER_HSV_UPPER` | Broad HSV range that captures water pixels. |
| `CLEAN_WATER_HSV_LOWER` / `CLEAN_WATER_HSV_UPPER` | Colour band treated as clean water. Anything outside it is flagged. |
| `TEXTURE_VAR_FLOOR` | Minimum local variance for a pixel to count as rough surface. |
| `TEXTURE_EDGE_ERODE` | Shoreline margin ignored by the texture check. |
| `WATER_CLOSE_KERNEL` | Kernel size used to bridge polluted patches inside the lake. |
| `MIN_CONTAMINATION_AREA` | Smallest blob (in pixels) kept as a real patch. |
| `SEVERITY_LOW_MAX` / `SEVERITY_MODERATE_MAX` | Coverage thresholds for severity classes. |

## Technology Stack

**Programming Language**
- Python

**Libraries**
- OpenCV
- NumPy

**Image Processing Concepts**
- HSV Colour Space
- Otsu Thresholding
- Morphological Operations
- Connected Component Analysis
- Local Variance Texture Analysis
- Contour Detection

## Project Structure

```text
Drone-Water-Pollution-Mapping/
│
├── water_pollution_mapping.py
├── generate_sample_images.py
│
├── sample_images/
│   ├── lake_day1_clean.jpg
│   ├── lake_day2_mild.jpg
│   ├── lake_day3_moderate.jpg
│   ├── lake_day4_severe.jpg
│   └── ground_truth.csv
│
├── results/
│   ├── *_water_mask.png
│   ├── *_contamination_mask.png
│   ├── *_overlay.jpg
│   ├── contamination_report.csv
│   └── contamination_report.json
│
├── requirements.txt
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project Directory

```bash
cd Drone-Water-Pollution-Mapping
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

For Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

If script execution is blocked:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Activate the environment again:

```powershell
.\venv\Scripts\Activate.ps1
```

### 5. Upgrade pip

```bash
python -m pip install --upgrade pip
```

### 6. Install Dependencies

```bash
pip install -r requirements.txt
```

The `requirements.txt` file contains:

```text
opencv-python
numpy
```

## How to Run the Project

### Option 1: Run on the Sample Images

Generate the simulated test images:

```bash
python generate_sample_images.py --outdir sample_images
```

Process the whole folder:

```bash
python water_pollution_mapping.py --folder sample_images --outdir results
```

### Option 2: Run on a Single Drone Image

```bash
python water_pollution_mapping.py --image path/to/drone_image.jpg --outdir results
```

### Option 3: Run on Your Own Folder of Images

```bash
python water_pollution_mapping.py --folder path/to/images --outdir results
```

Supported formats are `.jpg`, `.jpeg`, `.png`, `.bmp`, `.tif`, and `.tiff`.

## Sample Output

Running the pipeline on the included simulated lake images produces output like this in the terminal:

```text
Processing lake_day1_clean.jpg ...
  -> Coverage: 1.53%  Severity: Low
Processing lake_day2_mild.jpg ...
  -> Coverage: 8.36%  Severity: Low
Processing lake_day3_moderate.jpg ...
  -> Coverage: 22.05%  Severity: Moderate
Processing lake_day4_severe.jpg ...
  -> Coverage: 43.23%  Severity: Severe
```

## Validation

The images in `sample_images/` are **simulated**, not real drone photographs. The generator draws a lake with an irregular shoreline, vegetation texture, depth shading, sun glint, and algae and sediment plumes, then records the true contamination coverage in `ground_truth.csv`. Because the true values are known, they can be used to check the detector.

| Image | True Coverage | Detected Coverage | Severity |
|---|---|---|---|
| lake_day1_clean | 0.00% | 1.53% | Low |
| lake_day2_mild | 6.97% | 8.36% | Low |
| lake_day3_moderate | 22.28% | 22.05% | Moderate |
| lake_day4_severe | 48.11% | 43.23% | Severe |

These results show the detector separating clean, mild, moderate, and severe cases on simulated data. Accuracy on real imagery depends on lighting, water colour, and camera, so the thresholds in `Config` should be tuned for each site. For field results, replace the simulated images with real UAV footage.

## Output Files

For every processed image, the pipeline saves:

| File | Description |
|---|---|
| `<name>_water_mask.png` | Binary mask of the segmented water body. |
| `<name>_contamination_mask.png` | Binary mask of detected contaminated regions. |
| `<name>_overlay.jpg` | Original image with water outline, contamination highlight, and a coverage and severity banner. |
| `contamination_report.csv` | Summary table for all processed images. |
| `contamination_report.json` | The same summary in JSON format. |

## Limitations

- Detection is colour and texture based, so it cannot identify the type of pollutant, only that a surface region is abnormal.
- Thresholds are tuned for the included simulated images and need adjustment for real sites.
- Strong sun glare, shadows, or reflections of the sky can be mistaken for contamination.
- Coverage is measured in pixels of a single image and is not converted to real-world area, since that needs flight altitude and camera parameters.

## Project Objective

The objective of this project is to demonstrate how drone imagery and classical image processing can be used to locate and quantify water contamination in a repeatable, automated way.

By processing image sequences of the same site over time, the pipeline can also show whether pollution is spreading or receding.

## Future Enhancements

- Convert pixel coverage into real-world area using flight altitude and camera parameters.
- Georeferenced contamination maps using drone GPS metadata.
- Machine learning or deep learning segmentation trained on labelled aerial water images.
- Multispectral and thermal imagery support.
- Pollutant type classification (algae, oil, sediment).
- Interactive dashboard for browsing results and trends over time.

## Author

**Abhi Raksha**

LinkedIn: [Abhi Raksha](https://www.linkedin.com/in/abhi-raksha-9b3b80369/)
