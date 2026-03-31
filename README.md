# 👁️ Face & Eye Detection

A computer vision project that detects faces and eyes in both **static images** and **live webcam feeds** using OpenCV's Haar Cascade classifiers.

---

## 📌 Features

- Detect faces and eyes in static images
- Real-time face and eye detection via webcam
- Draws bounding boxes around detected faces (black) and eyes (green)
- Uses pre-trained Haar Cascade XML classifiers

---

## 🗂️ Project Structure

```
FaceEyeDetection/
│
├── cascades/
│   ├── haarcascade_frontalface_default.xml   # Pre-trained face classifier
│   └── haarcascade_eye.xml                   # Pre-trained eye classifier
│
├── images/
│   ├── children.jpg
│   ├── Hillary.jpg
│   ├── narcos.jpg
│   ├── svalley.jpg
│   └── Trump.jpg
│
├── detectFacesAndEyes.py     # Static image detection script
├── liveFacesAndEyes.py       # Live webcam detection script
├── results - 1.png           # Sample output 1
├── results - 2.png           # Sample output 2
└── README.md
```

---

## 🛠️ Requirements

- Python 3.x
- OpenCV

Install dependencies using pip:

```bash
pip install opencv-python
```

---

## 🚀 Usage

### 1. Static Image Detection

Detects faces and eyes in a single image file and displays the result step by step.

```bash
python detectFacesAndEyes.py
```

- Opens the image, detects faces, draws **black rectangles** around them
- For each detected face, detects eyes and draws **green rectangles** around them
- Press any key to advance through each detection step
- To change the input image, update this line in `detectFacesAndEyes.py`:

```python
image = cv2.imread('images/svalley.jpg')  # Change to your image path
```

---

### 2. Live Webcam Detection

Runs real-time face and eye detection using your system's webcam.

```bash
python liveFacesAndEyes.py
```

- Opens a live webcam window with detections overlaid
- The frame is flipped horizontally (mirror mode)
- Press **`q`** to quit the webcam window

---

## 🧠 How It Works

This project uses **Haar Cascade Classifiers** — a machine learning-based approach trained on thousands of positive and negative images.

1. The input frame/image is converted to **grayscale** (required for the classifier)
2. `detectMultiScale()` scans the image at multiple scales to find faces
3. For each detected face region, the same process is repeated to find eyes within that cropped area
4. Bounding boxes are drawn on the **original colour image** for visual output

---

## 📸 Sample Results

**Example 1**

![Result 1](results%20-%201.png)

**Example 2**

![Result 2](results%20-%202.png)

---

## ⚙️ Configuration

You can tune detection sensitivity by adjusting the parameters in `detectMultiScale()`:

| Parameter      | Description                                                                 |
|----------------|-----------------------------------------------------------------------------|
| `scaleFactor`  | How much the image size is reduced at each scale (e.g., `1.3` = 30% reduction) |
| `minNeighbors` | How many neighbors a candidate rectangle needs to be retained (higher = stricter) |

Example:
```python
faces = face_classifier.detectMultiScale(gray, scaleFactor=1.3, minNeighbors=5)
```

---

## 📄 License

This project is open-source and free to use for educational and personal purposes.
