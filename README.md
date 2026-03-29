# Urban MultiRep Bridge Dataset

## Overview
The **Urban MultiRep Bridge Dataset** is a multi-representation 3D urban dataset designed to support research in urban modelling, digital twins, and geospatial data integration. 

This dataset provides multiple representations of the same urban environment, including:
- **Semantic city models (CityGML)**
- **Surface-based models (semantic meshes)**
- **Radiance-based models (3D Gaussian Splatting)**

The dataset is introduced in the paper:

**"Bridging Semantic Mesh, CityGML, and Gaussian Splatting for Urban Modelling and Visualization"**  
(ISPRS Congress 2026, Toronto)

The main objective of this dataset is to enable:
- Cross-representation comparison  
- Benchmarking of 3D reconstruction methods  
- Evaluation of geometric, semantic, and radiometric consistency  
- Development of unified / canonical urban data models  

---

## Motivation
Urban digital twin applications require the integration of multiple 3D representations. However, existing datasets typically focus on a single representation (e.g., point clouds, meshes, or semantic models), limiting interoperability studies.

This dataset aims to:
- Provide a **consistent multi-representation dataset**
- Support **research on bridging different modelling paradigms**
- Enable **reproducible evaluation workflows**
- Serve as a **benchmark dataset for future studies**

---

## Dataset Contents

The dataset includes the following components:

### 1. Study Area
- Urban residential area (Indonesia)
- Includes buildings, vegetation, and urban elements
- Defined boundary provided in GIS formats

### 2. Source Data (Partial / Sample)
- UAV imagery (sample images)
- Camera parameters / poses
- Optional LiDAR-derived data (if included)

### 3. CityGML Models
- LoD1 building models
- LoD2 building models (if available)
- Semantic structure including buildings and vegetation

### 4. Semantic Mesh
- Triangle-based surface representation
- Object-level segmentation (if available)
- Formats: OBJ / GLB

### 5. Gaussian Splatting (3DGS)
- Trained radiance field models (or references)
- Camera parameters
- Rendering outputs

### 6. Evaluation Data
- Reference images (ground truth views)
- Rendered outputs from different representations
- Quantitative metrics:
  - PSNR
  - SSIM
  - LPIPS

---

## File Structure
