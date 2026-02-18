# Surflab

## Introduction

Surflab is a Python project providing an implementation of the SURF (Speeded Up Robust Features) feature detection and description algorithm. SURF is a local feature detector used in image processing and computer vision, and is an accelerated version of the SIFT algorithm.

## Key Features

- SURF keypoint detection
- Feature descriptor extraction
- Image matching functionality
- Compatibility with the OpenCV library

## Installation

### System Requirements

- Python 3.x
- NumPy
- OpenCV Python

### Installation Methods

Install via pip:

```bash
pip install surflab
```

Or install from source:

```bash
git clone https://gitee.com/zhuangbo/surflab.git
cd surflab
pip install .
```

## Quick Start

```python
import surflab
import cv2

# Load image
image = cv2.imread('your_image.jpg')

# Create SURF detector
surf = surflab.SURF()

# Detect keypoints and descriptors
keypoints, descriptors = surf.detectAndCompute(image, None)

# Draw keypoints
result = cv2.drawKeypoints(image, keypoints, None)

# Save result
cv2.imwrite('result.jpg', result)
```

## API Reference

### SURF Class

Main methods:

- `detectAndCompute(image, mask)` - Detect keypoints and compute descriptors
- `detect(image, mask)` - Detect keypoints only
- `compute(image, keypoints)` - Compute descriptors only

### Parameter Details

- `image`: Input image (numpy array)
- `mask`: Optional mask image
- `keypoints`: List of input keypoints

## Project Structure

```
surflab/
├── surflab/
│   ├── __init__.py
│   ├── surf.py          # Core SURF implementation
│   └── versions.py      # Version information
├── setup.py             # Installation configuration
├── README.rst           # English documentation
└── LICENSE              # Open source license
```

## Dependencies

- numpy>=1.19.0
- opencv-python>=4.0.0

## Version History

Refer to the `surflab/versions.py` file for detailed version update information.

## License

This project is licensed under the [MIT License](LICENSE). See the LICENSE file for details.

## Contribution Guidelines

Pull requests and issues are welcome to improve this project.

## Contact

- Project URL: https://gitee.com/zhuangbo/surflab
- Author: zhuangbo

## References

- Original SURF paper: Bay, H., Tuytelaars, T., Van Gool, L. "SURF: Speeded Up Robust Features"