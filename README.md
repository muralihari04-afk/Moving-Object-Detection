# Moving Object Detection using Computer Vision

A lightweight, real-time motion detection system built with **Python** and **OpenCV**. It reads frames from a webcam, compares each frame against a reference background, and draws a bounding box around anything that moves.

## Features

- Real-time detection from a live webcam feed
- Bounding boxes drawn around moving objects
- On-screen status label: `Normal` or `Moving Object detected`
- Status also printed to the console for easy logging
- Adjustable sensitivity (minimum contour area and threshold)
- Simple, dependency-light, and runs on a standard laptop

## How It Works

The script uses **background subtraction with frame differencing**:

1. **Capture**: reads a frame from the camera and resizes it to 1000 px wide for consistent processing speed.
2. **Grayscale**: converts the frame to grayscale to remove colour information that isn't needed.
3. **Gaussian blur** (21×21 kernel): smooths the image to suppress sensor noise and tiny pixel fluctuations.
4. **Reference frame**: the first processed frame is stored as the static background.
5. **Absolute difference**: each new frame is subtracted from the reference frame to highlight what has changed.
6. **Thresholding** (value 25): pixels with a difference above the threshold become white (motion), everything else black.
7. **Dilation** (2 iterations): fills small holes and merges nearby white regions into solid blobs.
8. **Contour detection**: finds the outlines of each blob.
9. **Area filtering**: contours smaller than the minimum area (500 px) are ignored as noise.
10. **Annotation**: a green bounding box is drawn around each remaining contour and the status text is updated.

```
Camera → Resize → Grayscale → Gaussian Blur → |Reference − Frame|
      → Threshold → Dilate → Find Contours → Filter by Area → Draw Boxes
```

## Requirements

- Python 3.7+
- A working webcam
- Libraries:
  - [`opencv-python`](https://pypi.org/project/opencv-python/)
  - [`imutils`](https://pypi.org/project/imutils/)

## Installation

```bash
# Clone the repository
git clone https://github.com/muralihari04-afk/Moving-Object-Detection.git
cd Moving-Object-Detection

# (Optional) create a virtual environment
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate

# Install dependencies
pip install opencv-python imutils
```

## Usage

```bash
python cameraTest.py
```

- A window titled **cameraFeed** opens showing the live video.
- Keep the scene still for the first second: the first frame becomes the background reference.
- Move in front of the camera and a green box appears around the motion, with the label **Moving Object detected** in the top-left corner.
- Press **`q`** to quit.

## Configuration

You can tune the behaviour by editing values in `cameraTest.py`:

| Parameter | Location | Default | Effect |
|---|---|---|---|
| `area` | top of file | `500` | Minimum contour area. Raise it to ignore small movements, lower it to detect finer ones. |
| Threshold value | `cv2.threshold(imgDiff, 25, 255, ...)` | `25` | Pixel difference needed to count as motion. Lower is more sensitive. |
| Blur kernel | `cv2.GaussianBlur(grayImg, (21, 21), 0)` | `(21, 21)` | Larger values smooth more noise but reduce detail. |
| Dilation iterations | `cv2.dilate(..., iterations=2)` | `2` | More iterations merge nearby motion regions into larger boxes. |
| Resize width | `imutils.resize(img, width=1000)` | `1000` | Smaller widths run faster; larger widths keep more detail. |
| Camera ID | `cv2.VideoCapture(0)` | `0` | Change to `1`, `2`, etc. to use a different camera. |

## Project Structure

```
.
├── cameraTest.py    # Main motion detection script
└── README.md
```

## Limitations

- **Static background assumption**: the first frame is used as the permanent reference, so if the camera moves or the lighting changes significantly, the whole frame may be flagged as motion. Restart the script to capture a new reference.
- **Objects that enter the scene and stay** (e.g. a chair moved into view) will keep being detected, since the background never updates.
- **No object classification**: it detects *that* something moved, not *what* it is.
- **Single camera, single window**: no recording or alert system is included.

## Future Improvements

- Adaptive background updating (e.g. running average) to handle lighting changes
- Switch to `cv2.createBackgroundSubtractorMOG2()` for more robust subtraction
- Save video clips or snapshots when motion is detected
- Email or push notifications for security-monitoring use cases
- Object classification using a model such as YOLO or MobileNet-SSD
- Motion logging with timestamps
- Graceful handling of camera read failures

## Applications

- Home or office security monitoring
- Intrusion detection
- Occupancy and activity detection
- Foundation for object tracking and surveillance projects

## Technologies Used

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)

## Author

**Murali Hariharan**
- GitHub: [muralihari04-afk](https://github.com/muralihari04-afk)
- LinkedIn: [murali-hariharan](https://www.linkedin.com/in/murali-hariharan-01299b257)

## License

This project is open source and available under the [MIT License](LICENSE).
