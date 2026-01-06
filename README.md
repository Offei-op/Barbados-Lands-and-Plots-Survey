# 📍 Barbados Lands and Surveys Plot Automation Solution [cite: 1]

## 📖 1. Overview and Objectives
This solution provides a fully automated pipeline for digitizing legacy survey plans for the **Barbados Lands and Surveys Department**.It addresses the challenge of converting rasterized historical maps into digital formats by leveraging a multi-modal AI architecture.It combines a fine-tuned **Large Vision-Language Model (LVLM)** for semantic extraction with a specialized **Computer Vision cascade** for precise geospatial mapping.

### 🎯 Core Objectives:
* **Metadata Extraction**: Automate the extraction of unstructured text fields (Surveyor Name, Date, Area, Parish, Address) using a fine-tuned Qwen3-VL model.
***Geospatial Digitization**: Convert static raster images of plots into georeferenced vector polygons (Shapefiles/WKT).
* **Coordinate Transformation**: Implement a custom affine transformation algorithm to map pixel coordinates to real-world Geographic Coordinate Systems (GCS) using detected Ground Control Points (GCPs).

---

## 🏗️ 2. Architecture Diagram 
The solution operates on two parallel streams that converge for the final output:

![Architecture Diagram](https://github.com/Offei-op/Barbados-Lands-and-Plots-Survey/blob/main/Picture1.png)

### 🚀 Pipeline Design:
* **Stream A (Semantic Extraction)**: Input Image ➡️ Fine-tuned Qwen3-VL (8B) ➡️ JSON Metadata.
* **Stream B (Geospatial Reconstruction)**: 
    1.  **GCP Identification**: Qwen3-VL identifies textual coordinate values.
    2.  **GCP Localization**: YOLO detects exact pixel locations on high-res crops.
    3.  **Boundary Segmentation**: Unet++ (EfficientNet-B4) generates a binary mask.
    4.  **Transformation**: Pixel-to-Geo Transformation using YOLO anchors.

---

## 🔄 3. ETL Process 
### 📥 Extract
* **Data Source**: High-resolution survey plan images provided by Zindi.

### 🛠️ Transform
* **Unet++ Preprocessing**: Images resized to **512x512** for optimal efficiency and performance.
* **YOLO Strategy**: Employs **Dynamic Cropping** (1024x1024 patches) to maintain high resolution for small "crosshair" features.
* **Normalization**: Standard ImageNet normalization for the EfficientNet-B4 backbone.

### 📤 Load
* **Output Format**: A **CSV submission file** containing extracted metadata and WKT (Well-Known Text) geometry strings.

---

## [cite_start]🤖 4. Data Modeling & Implementation 

| Component | Model | Strategy | Purpose |
| :--- | :--- | :--- | :--- |
| **Metadata Extraction** | Qwen3-VL (8B) | Fine-Tuned | Handles unique handwriting and layouts. |
| **GCP Localization** | Hybrid (Qwen + YOLO) | Multi-stage  | Identifies values and localizes pixel centers. |
| **Boundary Segmentation**| Unet++ | EfficientNet-B4  | Separates "Plot of Land" from background. |
| **Transformation** | Affine Algorithm | Custom Logic | Maps Pixel Space to the Barbados Grid. |

---

## 💻 5. Run Time & Hardware 
* **Training Hardware**: NVIDIA **L4 GPU**.
* **Inference Hardware**: NVIDIA **T4 GPU** (Google Colab / Kaggle).
* **Training Time**: < 8 hours for the complete pipeline.
* **Inference Speed**: Highly efficient; Unet++ is near real-time.

---

##  6. Performance Metrics
* Primary Metric**: IoU (Intersection over Union) for polygon accuracy.
* Secondary Metric**: Word Error Rate (WER) for text fields.
* Public Leaderboard Score**: **0.822507722**.

---

##  7. Error Handling 
* **GCP Fallback**: If YOLO finds < 3 points, the system degrades to a **Similarity transform** (2 points) to prevent failure.
* Geometry Validation**: WKT strings are validated using **Shapely** to ensure they form closed, valid polygons.
