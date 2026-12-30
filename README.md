# CV Seam Retile Warp

![OpenCV](https://img.shields.io/badge/OpenCV-4.8%2B-5C3EE8?logo=opencv&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)
[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-00C853?logo=github)](https://tanayprobo.github.io/cv-seam-retile-warp/)

> **Content-aware gradient-energy visualizer and dynamic-programming vertical seam carver.**

Category: **Computational Photography & Geometry**

## Features

- Computes Sobel gradient energy map and highlights minimum-energy seam
- Uses dynamic programming to find the least noticeable path top-to-bottom
- Great interactive visual explanation of Seam Carving


## Live Web Deployment

Run directly in your browser (webcam, image upload, or built-in animated demo — zero install):

👉 **https://tanayprobo.github.io/cv-seam-retile-warp/**

## Installation

```bash
git clone https://github.com/tanayProbo/cv-seam-retile-warp.git
cd cv-seam-retile-warp
pip install -r requirements.txt
```

## Usage

Run with live webcam:

```bash
python main.py
```

Run with an image or video file:

```bash
python main.py --input path/to/video_or_image
```

Run in built-in synthetic demo mode (no webcam required):

```bash
python main.py --demo --save-frame output.png --max-frames 30
```

## Controls

- `e`: Toggle energy heatmap overlay
- `q` or `Esc`: Quit
- `s`: Save a snapshot PNG

## Tech Stack

- Python 3
- OpenCV (`cv2`)
- NumPy

## License

MIT © 2026 [tanayProbo](https://github.com/tanayProbo)
