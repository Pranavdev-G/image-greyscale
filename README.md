# Deep-Learning
This is my deep learning Laboratory exercise - 1. 
#Image-Grayscale

# Digital Image Processing Simulator

## 1. Project Overview

The **Digital Image Processing Simulator** is a Python-based interactive application developed using Streamlit. It allows users to upload digital images and perform various image processing operations, including image visualization, pixel analysis, memory calculation, image sampling, and image quantization.

The application provides a simple graphical interface where users can explore fundamental concepts of Digital Image Processing and understand how different operations affect image quality, resolution, and storage requirements.

## 2. Project Objectives

- To develop an interactive image processing application using Python.
- To upload and visualize JPG and PNG images.
- To convert RGB images into grayscale images.
- To analyze image dimensions, pixels, bits, and bytes.
- To perform image sampling and observe resolution reduction.
- To perform image quantization using different intensity levels.
- To compare the results of different image processing operations.

## 3. Application Modules

### Module 1: Digital Image Viewer

The Digital Image Viewer module allows users to upload and visualize digital images.

**Features:**

- Upload images in JPG, JPEG, and PNG formats.
- Display the original RGB image.
- Convert RGB images into grayscale images.
- Display image width and height.
- Select individual pixel coordinates.
- Display RGB and grayscale pixel values.

**Working:**

The uploaded image is loaded using the Pillow library and converted into a NumPy array. OpenCV is used to convert the RGB image into grayscale format.

An RGB image consists of three color channels: Red, Green, and Blue. Each channel contains intensity values ranging from 0 to 255.

A grayscale image contains only one intensity channel, with values ranging from 0 (black) to 255 (white).

### Module 2: Bits and Bytes Analyzer

The Bits and Bytes Analyzer module calculates the memory requirements and pixel information of the uploaded image.

**Features:**

- Display image width and height.
- Calculate the total number of pixels.
- Calculate bits per pixel.
- Calculate image memory in bytes.
- Convert memory size into KB and MB.
- Display individual RGB pixel values.

**Working:**

The total number of pixels is calculated by multiplying the image width and height.

For a standard 24-bit RGB image, each pixel requires:

- Red channel: 8 bits
- Green channel: 8 bits
- Blue channel: 8 bits

Therefore, the total is 24 bits per pixel or 3 bytes per pixel.

**Formulas:**

- Total Pixels = Width × Height
- Bits Per Pixel = 8 × Number of Color Channels
- Memory (Bytes) = Total Pixels × 3
- Memory (KB) = Memory (Bytes) / 1024
- Memory (MB) = Memory (Bytes) / 1024²

The application uses NumPy's `nbytes` property to calculate the actual memory occupied by the RGB image array.

### Module 3: Image Sampling

The Image Sampling module reduces the spatial resolution of an image by decreasing its dimensions.

**Features:**

- Select sampling factors 2, 4, and 8.
- Reduce image resolution.
- Display the original image.
- Display the sampled image.
- Compare original and sampled dimensions.
- Calculate the reduction in total pixel count.

**Working:**

Sampling is the process of converting a continuous image into a discrete representation using a finite number of pixels.

In this application, users can select different sampling factors to reduce the image dimensions.

For example, consider an original image with dimensions of 800 × 600 pixels.

| Sampling Factor | New Dimensions | Total Pixels |
| --------------- | -------------- | ------------ |
| Original        | 800 × 600      | 480,000      |
| 2               | 400 × 300      | 120,000      |
| 4               | 200 × 150      | 30,000       |
| 8               | 100 × 75       | 7,500        |

The OpenCV `cv2.resize()` function is used to resize the image. The `INTER_AREA` interpolation method is used for image reduction.

**Formula:**

- New Width = Original Width / Sampling Factor
- New Height = Original Height / Sampling Factor
- Total Pixels = New Width × New Height

Pixel Count Reduction (%) = [(Original Pixels - Sampled Pixels) / Original Pixels] × 100

As the sampling factor increases, the number of pixels decreases, resulting in lower spatial resolution and possible loss of image details.

### Module 4: Image Quantization

The Image Quantization module reduces the number of intensity levels in a grayscale image.

**Features:**

- Convert the image into grayscale.
- Select intensity levels of 2, 4, 8, or 16.
- Generate quantized images.
- Compare original and quantized images.
- Display the number of selected intensity levels.
- Calculate the bits required per pixel.
- Display the grayscale intensity histogram.

**Working:**

Quantization is the process of mapping a continuous range of intensity values into a limited number of discrete intensity levels.

A standard 8-bit grayscale image contains 256 intensity levels ranging from 0 to 255.

The application allows users to reduce these intensity levels.

| Intensity Levels | Bits Required Per Pixel |
| ---------------- | ----------------------- |
| 2                | 1 bit                   |
| 4                | 2 bits                  |
| 8                | 3 bits                  |
| 16               | 4 bits                  |
| 256              | 8 bits                  |

**Formula:**

Bits Required Per Pixel = log₂(Number of Intensity Levels)

The NumPy library is used to normalize pixel intensity values, map them to the selected number of levels, and convert them back into the 0–255 intensity range.

When the number of intensity levels decreases, the image contains fewer shades of gray, which may reduce its visual quality.

## 4. Technologies and Libraries Used

| Technology   | Purpose                                              |
| ------------ | ---------------------------------------------------- |
| Python       | Main programming language                            |
| Streamlit    | Development of the interactive user interface        |
| OpenCV       | Image processing, grayscale conversion, and resizing |
| NumPy        | Numerical operations and pixel analysis              |
| Pillow (PIL) | Image loading and RGB conversion                     |
| Matplotlib   | Image intensity histogram visualization              |

## 5. Project Structure

```text
Digital-Image-Processing-Simulator/
│
├── app.py
│
├── requirements.txt
│
└── README.md
```

## 6. Installation and Setup

### Step 1: Install Python

Download and install Python from the official website:

[https://www.python.org/downloads/](https://www.python.org/downloads/)

### Step 2: Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
```

### Step 3: Navigate to the Project Folder

```bash
cd Digital-Image-Processing-Simulator
```

### Step 4: Install Required Libraries

```bash
py -m pip install streamlit opencv-python numpy matplotlib pillow
```

Alternatively, if a `requirements.txt` file is available:

```bash
py -m pip install -r requirements.txt
```

### Step 5: Run the Application

```bash
py -m streamlit run app.py
```

### Step 6: Open the Application

The application will automatically open in your default web browser.

If it does not open automatically, access the local URL displayed in the terminal, usually:

```text
http://localhost:8501
```

## 7. How to Use the Application

1. Launch the application using Streamlit.
2. Upload an image in JPG, JPEG, or PNG format.
3. Open the Image Viewer module to view RGB and grayscale images.
4. Explore the Bits and Bytes Analyzer to examine image dimensions, pixel count, and memory usage.
5. Open the Image Sampling module and select a sampling factor of 2, 4, or 8.
6. Compare the original and sampled image dimensions and pixel counts.
7. Open the Image Quantization module.
8. Select an intensity level of 2, 4, 8, or 16.
9. Compare the original grayscale image with the quantized image.
10. Analyze the intensity histogram and observe the effect of intensity-level reduction.

## 8. Key Concepts Covered

This application demonstrates the following fundamental Digital Image Processing concepts:

- Digital Image Representation
- RGB Color Model
- Grayscale Image Conversion
- Pixel Representation
- Image Dimensions
- Bits Per Pixel
- Image Memory Calculation
- Spatial Resolution
- Image Sampling
- Intensity Resolution
- Image Quantization
- Grayscale Intensity Histogram

## 9. Sampling vs Quantization

| Sampling                         | Quantization                                      |
| -------------------------------- | ------------------------------------------------- |
| Reduces spatial resolution.      | Reduces intensity resolution.                     |
| Affects the number of pixels.    | Affects the number of intensity levels.           |
| Changes image dimensions.        | Maintains image dimensions.                       |
| Reduces spatial details.         | Reduces the number of available intensity shades. |
| Controls pixel sampling density. | Controls intensity representation.                |

## 10. Expected Outcomes

After completing this application, users will be able to:

- Understand how digital images are represented using pixels.
- Visualize RGB and grayscale image formats.
- Calculate image memory requirements.
- Identify individual pixel intensity values.
- Understand the relationship between sampling factor and image resolution.
- Understand the effect of quantization on grayscale image quality.
- Compare different image processing techniques interactively.

## 11. Future Enhancements

The application can be extended with additional image processing features:

- Image histogram equalization.
- Image thresholding.
- Image filtering and noise removal.
- Image compression analysis.
- Edge detection.
- Image enhancement.
- Image format conversion.
- Download processed images.

## 12. Conclusion

The Digital Image Processing Simulator provides an interactive environment for understanding fundamental digital image processing operations. By combining image visualization, bits and bytes analysis, sampling, and quantization in a single application, users can practically explore how digital images are represented, processed, and modified.

The project demonstrates the application of Python programming, OpenCV, NumPy, Pillow, Matplotlib, and Streamlit in developing a practical Digital Image Processing application.

---

**Project Name:** Digital Image Processing Simulator

**Programming Language:** Python

**Application Framework:** Streamlit

**Domain:** Digital Image Processing
