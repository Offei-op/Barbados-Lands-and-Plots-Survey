# [cite_start]Barbados Lands and Surveys Plot Automation Solution [cite: 1]

## [cite_start]1. Overview and Objectives [cite: 2]
[cite_start]This solution provides a fully automated pipeline for digitizing legacy survey plans for the Barbados Lands and Surveys Department. [cite: 4] [cite_start]It addresses the challenge of converting rasterized historical maps into digital formats by leveraging a multi-modal AI architecture [cite: 5] [cite_start]that combines a fine-tuned Large Vision-Language Model (LVLM) with a specialized Computer Vision cascade for precise geospatial mapping. [cite: 6]

### Core Objectives:
* [cite_start]**Metadata Extraction:** Automate the extraction of unstructured text fields (Surveyor Name, Date, Area, Parish, Address) using a fine-tuned Qwen3-VL model. [cite: 8]
* [cite_start]**Geospatial Digitization:** Convert static raster images of plots into georeferenced vector polygons (Shapefiles/WKT). [cite: 9]
* [cite_start]**Coordinate Transformation:** Implement a custom affine transformation algorithm to map pixel coordinates to real-world Geographic Coordinate Systems (GCS) using detected Ground Control Points (GCPs). [cite: 10]

---

## [cite_start]2. Architecture Diagram [cite: 11]
[cite_start]The solution operates on two parallel streams that converge for the final output: [cite: 13]



### [cite_start]Pipeline Design: [cite: 12]
* [cite_start]**Stream A (Semantic Extraction):** Raw Image → Fine-tuned Qwen3-VL (8B) → JSON Metadata. [cite: 14]
* [cite_start]**Stream B (Geospatial Reconstruction):** [cite: 15]
    * [cite_start]**Step 1:** Qwen3-VL identifies textual GCP values. [cite: 16]
    * [cite_start]**Step 2:** YOLO detects exact GCP pixel locations on high-resolution crops. [cite: 17]
    * [cite_start]**Step 3:** Unet++ (EfficientNet-B4) performs boundary segmentation. [cite: 18]
    * [cite_start]**Step 4:** Custom algorithm executes the Pixel-to-Geo transformation. [cite: 19]

---

## [cite_start]3. ETL Process [cite: 20]
### [cite_start]Extract [cite: 21]
* [cite_start]**Data Source:** High-resolution survey plan images provided by Zindi. [cite: 22]

### [cite_start]Transform [cite: 23]
* [cite_start]**Unet++ Preprocessing:** Images are resized to 512x512 to balance computational efficiency and segmentation performance. [cite: 25, 26]
* **YOLO Strategy:** Employs **Dynamic Cropping**; [cite_start]1024x1024 patches are extracted based on Qwen’s initial localization to maintain high resolution for small "crosshair" features. [cite: 27, 28, 29]
* [cite_start]**Normalization:** Standard ImageNet normalization is applied to the EfficientNet-B4 backbone. [cite: 30]

### [cite_start]Load [cite: 31]
* [cite_start]**Output Format:** Generates a CSV submission file containing extracted metadata and WKT (Well-Known Text) geometry strings. [cite: 32]

---

## [cite_start]4. Data Modeling & Implementation [cite: 33]

### [cite_start]Component 1: Metadata Extraction (Qwen3-VL 8B) [cite: 34]
* [cite_start]**Model:** Qwen3-VL (8B). [cite: 35]
* [cite_start]**Strategy:** Fine-tuned specifically on the survey dataset to handle unique handwriting styles and Barbados-specific map layouts. [cite: 36]
* [cite_start]**Fields Extracted:** Plot Number, Surveyor Name, Area, Certified Date, Parish, Address, and more. [cite: 37]

### [cite_start]Component 2: GCP Localization (Hybrid) [cite: 38]
* [cite_start]**Identification:** Qwen3-VL reads the coordinate values written on the map (e.g., "North: 5000"). [cite: 40]
* [cite_start]**Localization:** A YOLO model scans cropped patches to pinpoint the exact pixel center (x, y) of physical ground markers. [cite: 41]

### [cite_start]Component 3: Boundary Segmentation (Unet++) [cite: 42]
* [cite_start]**Architecture:** Unet++ with an **EfficientNet-B4** backbone. [cite: 43, 44]
* [cite_start]**Purpose:** Generates a binary mask separating the plot land from the background. [cite: 45]
* [cite_start]**Performance:** Nested skip pathways capture fine boundary lines better than standard architectures. [cite: 46]

### [cite_start]Component 4: Coordinate Transformation Algorithm [cite: 47]
* [cite_start]**Logic:** Custom Affine Transformation. [cite: 48]
* [cite_start]**Process:** Calculates a transformation matrix using GCP anchors to map pixel space to the Barbados Grid (Geographic Space). [cite: 50]

---

## [cite_start]5. Inference Workflow [cite: 51]
1. [cite_start]**Load Image:** Input the raw survey plan. [cite: 52]
2. [cite_start]**Text Analysis:** Qwen3-VL reads metadata and GCP coordinate values. [cite: 53]
3. [cite_start]**Pinpoint Markers:** YOLO identifies GCP pixel locations on high-res crops. [cite: 54]
4. [cite_start]**Segmentation:** Unet++ (512x512) segments the full plot shape. [cite: 55]
5. [cite_start]**Transformation:** The script converts the mask into a Latitude/Longitude polygon. [cite: 56]

---

## [cite_start]6. Run Time & Hardware [cite: 57]
* [cite_start]**Training:** NVIDIA L4 GPU; complete pipeline training in < 8 hours. [cite: 58, 60]
* [cite_start]**Inference:** NVIDIA T4 GPU (Google Colab / Kaggle). [cite: 59]
* [cite_start]**Efficiency:** Segmentation is near real-time; total inference time is mostly consumed by the LVLM. [cite: 61]

---

## [cite_start]7. Performance Metrics [cite: 62]
* [cite_start]**Primary Metric:** IoU (Intersection over Union) for polygon accuracy. [cite: 63]
* [cite_start]**Secondary Metric:** Word Error Rate (WER) for text fields. [cite: 64]
* [cite_start]**Public Leaderboard Score:** 0.822507722. [cite: 66]

---

## [cite_start]8. Error Handling [cite: 68]
* [cite_start]**GCP Fallback:** If YOLO finds < 3 points, the system degrades to a **Similarity transform** (2 points) to prevent failure. [cite: 69]
* [cite_start]**Geometry Validation:** WKT strings are validated using **Shapely** to ensure they form closed, valid polygons. [cite: 70]
