# AI-Powered Smart Surveillance and Object Detection System

An interactive Python Computer Vision and Smart Surveillance prototype combining nine CV modules into a single CLI application ([main.py](main.py)).

## Features & Modules

When you run `main.py`, you can choose from four interactive modes covering nine computer vision tasks:

1. **Image Laboratory (`1`)**
   - Resizes input images to `640x480` and converts to grayscale
   - Histogram equalization (`cv2.equalizeHist`) and Canny edge detection
   - Otsu thresholding and connected-component foreground segmentation
   - Feature descriptors: Histogram of Oriented Gradients (HOG) and Local Binary Patterns (LBP)
   - Frontal face detection using OpenCV Haar Cascades
   - Saves a 9-panel comparison dashboard to `outputs/image_dashboard.png`

2. **YOLO Object Detection (`2`)**
   - Runs `YOLO11n` (`ultralytics`) object detection on an image
   - Prints detected class labels and confidence scores
   - Saves the annotated output to `outputs/objects.jpg`

3. **Video Motion, Optical Flow & Tracking (`3`)**
   - Supports video files or live webcam input (`0`)
   - MOG2 background subtraction and contour-based motion bounding boxes
   - Dense Farneback optical flow visualization (HSV color mapping)
   - Optional `YOLO11n` + `ByteTrack` multi-object tracking
   - Optional periodic OCR logging every 30 frames (`outputs/video_ocr.txt`)
   - Saves a 2×2 surveillance dashboard video to `outputs/processed_video.mp4` (press `Q` to quit live view)

4. **Optical Character Recognition / OCR (`4`)**
   - Preprocesses images with grayscale conversion and Otsu binarization
   - Extracts text via `pytesseract` (`--psm 11`) and saves results to `outputs/ocr.txt`

## Project Structure

```text
.
├── inputs/
│   ├── astronaut.jpg       # Sample image for Image Laboratory / Face Detection
│   ├── cat.jpg             # Sample image for YOLO Object Detection
│   ├── motion_demo.mp4     # Synthetic sample video for motion & optical flow
│   └── ocr_sign.png        # Synthetic sign image for OCR
├── main.py                 # All 9 computer vision modules & interactive CLI menu
├── requirements.txt        # Python dependencies
├── .gitignore
└── README.md
```

## Prerequisites

- **Python 3.10 or 3.11**
- **Tesseract OCR** *(required only for OCR modes)*:
  Install from the official guide: <https://tesseract-ocr.github.io/tessdoc/Installation.html>.
  The script automatically checks `TESSERACT_CMD`, system `PATH`, and `C:\Program Files\Tesseract-OCR\tesseract.exe`.
- **Internet connection on first YOLO run**: `ultralytics` automatically downloads `yolo11n.pt` pretrained weights on first use.

## Installation & Usage

```bash
python -m pip install -r requirements.txt
python main.py
```

### Interactive Menu

```text
1. Image laboratory  2. YOLO detection  3. Video motion/tracking  4. OCR  0. Exit
```

Press **Enter** at the file path prompt in any mode to run with the bundled sample media in `inputs/`, or provide your own authorized image/video path (enter `0` in Video mode for webcam).

## Credits & Disclaimer

- Sample photographs (`astronaut.jpg` and `cat.jpg`) are from `scikit-image`; see <https://scikit-image.org/docs/stable/api/skimage.data.html> for image credits and redistribution terms.
- `ocr_sign.png` and `motion_demo.mp4` are synthetic test assets.
- Use only authorized media and do not publish private surveillance recordings or personal text.
- This project is an educational prototype, not a validated security product. Processing speed depends on hardware.
