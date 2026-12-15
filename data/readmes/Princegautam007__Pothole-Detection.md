# Pothole-Detection
# 🚧 AI-Based Pothole Detection and Severity Classification Using YOLOv8

## 📌 Overview

This project presents an AI-powered **Pothole Detection System** using YOLOv8 (You Only Look Once) and Computer Vision techniques.

The system detects potholes in road images and videos and classifies their severity into three categories: **Low, Medium, and High**, based on the relative area of the detected pothole.

The primary objective is to explore how deep learning and computer vision can contribute to road monitoring and infrastructure maintenance.

## ✨ Features

- **Real-Time Object Detection:** Detects potholes using the YOLOv8 object detection model.
- **Image Detection:** Identifies potholes in road images.
- **Video Detection:** Processes road videos and detects potholes across video frames.
- **Severity Classification:** Categorizes detected potholes into Low, Medium, and High severity levels.
- **Model Evaluation:** Evaluates performance using Precision, Recall, mAP@50, and mAP@50-95.
- **Visual Results:** Generates annotated images, prediction outputs, and evaluation graphs.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| YOLOv8 | Object detection |
| OpenCV | Image and video processing |
| Roboflow | Dataset management |
| Ultralytics | YOLO model training and inference |
| NumPy | Numerical operations |
| Google Colab | Development and model training |

## ⚙️ Project Workflow

1. Dataset collection and preparation using Roboflow.
2. Dataset downloading and preprocessing.
3. Loading the pretrained YOLOv8n model.
4. Training the model on the pothole dataset.
5. Evaluating model performance using validation metrics.
6. Detecting potholes in test images and road videos.
7. Assigning severity levels based on detected bounding-box area.
8. Generating visual prediction results.

## 📊 Model Training

The YOLOv8n model is trained using the following configuration:

| Parameter | Value |
|---|---|
| Model | YOLOv8n |
| Epochs | 50 |
| Image Size | 640 × 640 |
| Batch Size | 16 |
| Patience | 10 |
| Confidence Threshold | 0.25 |

## 🚦 Severity Classification

The project uses the relative area of a detected bounding box to estimate pothole severity.

- **Low:** Relative area below 2%.
- **Medium:** Relative area between 2% and 8%.
- **High:** Relative area of 8% or more.

Note: This is a preliminary area-based heuristic, not an engineering assessment of actual road damage.

## 📈 Model Evaluation

The model is evaluated using:

- Precision
- Recall
- Mean Average Precision (mAP@50)
- Mean Average Precision (mAP@50-95)
- F1 Score

Actual evaluation scores can be added here after running the final test evaluation.

## 📂 Project Structure

```text
Pothole-Detection/
│
├── Pothole_Detection_YOLOv8.ipynb
├── README.md
├── dataset/
│   ├── train/
│   ├── valid/
│   ├── test/
│   └── data.yaml
│
├── runs/
│   └── detect/
│       └── pothole/
│
└── results/
    ├── prediction_images/
    ├── prediction_video/
    └── evaluation_graphs/
```

*Note: The dataset, trained weights, and generated outputs should be added separately if you choose to include them in the repository.*

## ▶️ How to Run

1. Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

2. Install the dependencies:

```bash
pip install ultralytics roboflow opencv-python numpy
```

3. Open the notebook in Google Colab or Jupyter Notebook.

4. Configure your Roboflow API key securely.

5. Run the notebook cells sequentially to download the dataset, train the model, evaluate performance, and perform pothole detection.

## 🔮 Future Improvements

- Improve severity estimation using pothole depth and actual dimensions.
- Integrate GPS coordinates for pothole location tracking.
- Develop a mobile application for road inspection.
- Build a dashboard to visualize detected potholes.
- Explore real-time detection using a camera mounted on a vehicle.

## 👨‍💻 Author

**Prince Gautam**

AI / Machine Learning | Deep Learning | Computer Vision

---

⭐ If you find this project interesting, consider giving this repository a star!
