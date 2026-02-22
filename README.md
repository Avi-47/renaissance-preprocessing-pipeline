# Renaissance Preprocessing Pipeline

**Preprocessing pipeline for scanned historical images using OpenCV**

---

## Overview

This repository provides a complete preprocessing pipeline for scanned historical images.  
It is designed to prepare images for tasks like **OCR, archival digitization, and analysis**.  

The pipeline performs the following steps:

1. **Grayscale conversion** – Converts color images to grayscale.  
2. **Noise removal** – Removes Gaussian or salt-and-pepper noise using Non-Local Means Denoising.  
3. **Median Blur** – Smooths small noise while preserving edges.  
4. **Thresholding** – Global and adaptive thresholding to convert grayscale to binary images.  
5. **Deskewing** – Corrects slight rotations in scanned documents for better readability.  

---

## Features / Pipeline Steps

### 1. Grayscale
```python
img_gray = cv.cvtColor(image, cv.COLOR_BGR2GRAY)
