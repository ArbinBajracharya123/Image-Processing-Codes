# Image Processing Lab

This repository contains the source code for the Image Processing lab work.

## Lab List

| S.N. | Lab Title | Folder |
|------|-----------|--------|
| 1 | Introduction to Digital Images: Loading and Displaying Images, Creating Images from Scratch, Sampling and Quantization, Neighborhood and Connectivity, Magnification | `Lab01_Digital_Images` |
| 2 | Spatial Domain Image Enhancement: Gray Level Transformations, Bit Plane Slicing, Histogram Processing, Histogram Matching | `Lab02_Image_Enhancement` |
| 3 | Spatial Filtering: Basic Spatial Filtering, Non-linear Filters, Sharpening Filters, Unsharp Masking | `Lab03_Spatial_Filtering` |
| 4 | Frequency Domain Processing: Fourier Transform Basics, Frequency Domain Filters, Band-pass and Band-reject Filters, Other Image Transforms | `Lab04_Frequency_Domain` |
| 5 | Image Restoration and Compression: Noise Models, Restoration Filters, Huffman Coding, Run-Length Encoding | `Lab05_Restoration_and_Compression` |
| 6 | Morphological Image Processing: Basic and Advanced Morphological Operations | `Lab06_Morphological_Processing` |
| 7 | Image Segmentation: Edge Detection, Thresholding Techniques, Region-Based Segmentation, Hough Transform | `Lab07_Image_Segmentation` |

## Source Code Organization

Each lab has its own folder, named after the lab number and topic. The folder contains the Jupyter notebooks (`.ipynb`) and images used in that lab. Where a lab has more than one exercise, each exercise is kept in a separate notebook or under its own heading.

For example, the folder for Lab 1 covers Exercises 1.1 to 1.4, from loading images to neighborhood and connectivity.

## Requirements

- Python 3
- Jupyter Notebook, JupyterLab or VS Code with the Jupyter extension
- OpenCV, NumPy, Matplotlib, scikit-image, and scipy

Install the libraries with:

```bash
pip install opencv-python numpy matplotlib scikit-image scipy
```

## How to Use

1. Clone or download this repository.
2. Open the folder of the lab you want.
3. Open the notebook and run the cells in order.
