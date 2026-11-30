# Digital Image Processing Lab

This repository contains the laboratory exercises and Python implementations for the **Digital Image Processing Sessional (DIP)** course (CSE 454).

The programs are implemented using **Python, OpenCV, NumPy, Matplotlib, and Google Colab**. The repository covers basic image processing operations, intensity transformations, histogram processing, spatial filtering, and binary morphological operations, and shows how digital images can be loaded, analyzed, transformed, and manipulated programmatically.

---

## 🛠️ Technologies & Tools

- Python
- OpenCV (`cv2`)
- NumPy
- Matplotlib
- Google Colab
- Jupyter Notebook

---

## 📁 Repository Contents

| Notebook | Lab | Topic |
|---|---|---|
| `DIP_lab_001.ipynb` | Lab 01 | Basic image processing operations |
| `DIP_lab_002.ipynb` | Lab 02 | Point processing operations (resizing & cropping) |
| `DIP_lab_003.ipynb` | Lab 03 | Image enhancement techniques (digital negative) |
| `DIP_lab_004.ipynb` | Lab 04 | Application of logarithmic transformation |
| `DIP_lab_005.ipynb` | Lab 05 | Power-law (gamma) transformation |
| `DIP_lab_006.ipynb` | Lab 06 | Brightness, contrast, and negative transformation |
| `DIP_lab_007.ipynb` | Lab 07 | Implementation of histogram equalization |
| `DIP_lab_008.ipynb` | Lab 08 | Different types of image filtering |
| `DIP_lab_009.ipynb` | Lab 09 | Binary morphological operations |

---

## 📚 Lab Exercises

### Lab 01 — Basic image processing operations

This lab introduces the basic concepts of digital images and demonstrates how to:

- Load an image using OpenCV
- Display images using Matplotlib
- Check image dimensions and properties
- Access individual pixel values
- Modify pixel values
- Draw basic shapes such as circles, rectangles, lines
- Add text to an image
- Convert BGR images to RGB
- Convert RGB images to grayscale

---

### Lab 02 — Image Resizing & Point Processing Operations

This lab focuses on basic geometric image operations.

#### Image Resizing

- Read an image using OpenCV
- Check the original image dimensions
- Resize an image to a specific width and height
- Compare the original and resized images

#### Image Cropping

- Determine image height and width
- Calculate cropping coordinates
- Perform center cropping
- Extract a specific region from an image
- Display and compare the original and cropped images

---

### Lab 03 — Image enhancement techniques (Digital Negative)

This lab demonstrates the **Digital Image Negative** transformation.

The grayscale image is converted into its negative using:

**Negative = 255 - Pixel**

- Loads an input image
- Converts it to grayscale
- Applies the negative transformation
- Displays the original grayscale image and its negative
- Displays selected pixel values

---

### Lab 04 — Application of Logarithmic Transformation

This lab applies the **log transformation** to expand dark intensity values and compress bright ones, which is useful for enhancing detail in dark regions and for displaying images with a large dynamic range.

**Formula:** `s = c · log(1 + r)`

where `r` is the input pixel value, `s` is the output pixel value, and `c` is a scaling constant:

`c = 255 / log(1 + r_max)`


- Uploads and reads the image in grayscale
- Converts the image to `float32` before applying the logarithm
- Computes the scaling constant `c` from the maximum pixel value
- Applies the transformation to all pixels (vectorized with NumPy; `np.log` is the natural logarithm)
- Converts the result back to `uint8`
- Displays the original and log-transformed images side by side

---

### Lab 05 — Power-Law (Gamma) Transformation

This lab applies the **power-law (gamma) transformation**, which can either brighten or darken an image depending on the value of gamma.

**Formula:** `s = c · r^γ` (with `c = 1` on a normalized image)

- Reads the image in grayscale
- Normalizes pixel values to the range `[0, 1]`
- Applies `np.power(normalized, gamma)`
- Scales the result back to `[0, 255]` and converts to `uint8`
- Displays the original and gamma-corrected images

| Gamma (γ) | Effect |
|---|---|
| γ < 1 | Image becomes brighter (dark regions are expanded) |
| γ = 1 | No change (identity) |
| γ > 1 | Image becomes darker (bright regions are compressed) |

---

### Lab 06 — Brightness, Contrast, and Negative Transformation

This lab demonstrates three basic point-processing transformations on a color image (converted from BGR to RGB for display).

| Transformation | Formula | Effect |
|---|---|---|
| Brightness | `s = r + β` (β = 50) | Whole image becomes uniformly brighter/darker |
| Contrast | `s = α · r` (α = 1.5) | Difference between dark and bright regions increases |
| Negative | `s = 255 − r` | Intensities are inverted |

The lab shows two ways of implementing them:

- Using `cv2.convertScaleAbs(image, alpha, beta)`, which computes `α·r + β` and automatically saturates the result to `[0, 255]`
- Manually, using `np.clip()` — the image is first converted to `int16` (or `float32`) so that values above 255 do not overflow (wrap around) in `uint8`, then clipped to `[0, 255]` and converted back to `uint8`

---

### Lab 07 — Implementation of Histogram Equalization

This lab improves image contrast by redistributing pixel intensities using **histogram equalization**.

- Reads the image in grayscale
- Computes the original histogram with `cv2.calcHist`
- Applies `cv2.equalizeHist` to the image
- Computes the histogram of the equalized image
- Displays the original image, its histogram, the equalized image, and its histogram in a 2 × 2 grid

**Theory:** For each intensity level `r_k`, the probability is `p(r_k) = n_k / N`, the cumulative distribution is `CDF(r_k) = Σ p(r_j)`, and the new intensity is `s_k = round((L − 1) · CDF(r_k))`, where `L = 256`.

---

### Lab 08 — Different Types of Image Filtering

This lab explores spatial filtering, in which a kernel (mask) is convolved with the image to smooth, denoise, or sharpen it.

Typical filters covered:

- Averaging (box) filter
- Gaussian filter
- Median filter
- Sharpening / edge-enhancing filters

For each filter, the original and filtered images are displayed side by side to compare their effects (noise reduction, blurring, edge preservation, and sharpening).

---

### Lab 09 — Binary Morphological Operations

This lab implements basic **morphological operations** on binary images using a structuring element (kernel).

- Reads the image in grayscale and converts it to a binary image using thresholding
- Defines a structuring element (e.g., a 3 × 3 kernel of ones)
- Applies **Erosion** (`cv2.erode`) — shrinks foreground objects and removes small noise
- Applies **Dilation** (`cv2.dilate`) — expands foreground objects and fills small gaps
- Combines the two to obtain **Opening** (erosion → dilation) and **Closing** (dilation → erosion)

---

## 🔄 Basic Workflow

**Input Image → Read Image using OpenCV → Image Processing → Display Result using Matplotlib → Save Processed Image**

---

## 🚀 How to Run

### Using Google Colab

1. Open the required `.ipynb` file in Google Colab.
2. Run the cells sequentially.
3. Upload an input image when requested.
4. The program will process and display the result.
5. Processed images can be saved/downloaded from the Colab environment.

### Using a Local Python Environment

Install the required libraries:

```bash
pip install opencv-python matplotlib numpy
```

Then run the Python scripts or open the notebooks using Jupyter Notebook.

> **Note:** The notebooks use `google.colab.files.upload()` for image upload. When running locally, replace it with a direct file path in `cv2.imread()`.

---

## 🎯 Learning Objectives

Through these laboratory exercises, the following concepts are practiced:

- Digital image representation
- Image dimensions and channels
- Pixel-level operations
- Color space conversion
- Grayscale image processing
- Image resizing and cropping
- Digital negative transformation
- Logarithmic and power-law (gamma) intensity transformations
- Brightness and contrast adjustment
- Histogram computation and histogram equalization
- Spatial filtering (smoothing and sharpening)
- Binary morphological operations (erosion, dilation, opening, closing)
- Basic image visualization
- Image input/output using OpenCV