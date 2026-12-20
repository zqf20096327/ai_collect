# 🤟 ASL Sign Language Reader

**Real-Time American Sign Language (ASL) Alphabet Recognition Using Python, OpenCV & MediaPipe**

ASL Sign Language Reader is a real-time computer vision application that recognizes American Sign Language alphabet gestures (A–Z) through your webcam. It converts hand signs into typed letters and can speak the generated text aloud using voice output.

## ✨ Features

- 🤟 **A–Z Recognition** – Recognizes all 26 ASL alphabet hand shapes.
- 📷 **Live Webcam Detection** – Reads hand gestures directly from your camera.
- ⌨️ **Automatic Letter Typing** – Converts recognized signs into text.
- 🔊 **Text-to-Speech** – Speaks the generated sentence aloud.
- 🧠 **Machine Learning Model** – Uses MediaPipe hand landmarks and a trained classifier.
- 📝 **Personal Teaching Mode** – Train the model with your own hand gestures.
- 🗑️ **Delete & Space Gestures** – Supports special actions for editing text.
- 🖼️ **Image Recognition** – Recognizes signs from images.
- 🎥 **Video Recognition** – Processes sign language from video files.
- ⚙️ **Customizable Settings** – Adjust confidence, detection time, and repeat intervals.
- 🚀 **Automatic Setup** – Creates a virtual environment and installs dependencies on the first run.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python 3.9 | Core programming |
| OpenCV | Webcam and image processing |
| MediaPipe | Hand landmark detection |
| Machine Learning | Gesture classification |
| NumPy | Numerical processing |
| Joblib | Model storage |
| Text-to-Speech | Voice output |

## 🚀 Installation & Setup

### Requirements
- Windows PC
- Python 3.9
- Webcam
- Internet connection for the first setup

### Quick Start

1. Clone the repository:

```bash
git clone https://github.com/rsamwilson2323-cloud/Sign-Language-Reader.git
```

2. Open the project folder:

```bash
cd Sign-Language-Reader
```

3. Double-click `run.bat`.

Alternatively, launch it through CMD:

```bash
run.bat
```

**First Run:**
- Creates a Python virtual environment (`.venv`).
- Installs the required libraries.
- Downloads the gesture dataset.
- Trains and saves the machine learning model.

**Next Runs:** Launches directly without repeating the initial setup.

## 🎮 How to Use

1. Start the application.
2. Position your palm toward the webcam.
3. Keep your entire hand visible.
4. Use a plain background with good lighting.
5. Hold a hand sign for approximately one second to type its letter.
6. Continue holding to repeat the letter.

### ⌨️ Keyboard Shortcuts

| Key | Action |
|---|---|
| SPACE | Insert a space |
| BACKSPACE | Delete a letter |
| ENTER | Speak the sentence |
| C | Clear the text |
| V | Toggle voice output |
| H | Hide / Show help |
| T | Enable teaching mode |
| Q / ESC | Quit application |

## 🧠 Personal Teaching Mode

Different cameras and hands may produce different recognition results.

To improve recognition:

1. Press `T` to enable teaching mode.
2. Press the corresponding alphabet key.
3. Hold the required hand gesture for approximately 5 seconds.
4. Your samples are saved in `data/personal.csv`.
5. The model automatically retrains.

To reset personal training data, delete:

```text
data/personal.csv
data/model.joblib
```

## 🖼️ Additional Commands

Run the model without opening a camera:

```bash
run.bat --selftest
```

Recognize a sign from an image:

```bash
run.bat --image pic.jpg
```

Recognize signs from a video:

```bash
run.bat --video clip.mp4
```

Use a secondary webcam:

```bash
run.bat --camera 1
```

## ⚙️ Configuration

You can customize the following parameters in `sign_reader.py`:

- `MIN_CONF` – Minimum prediction confidence.
- `HOLD_SECONDS` – Time required to register a letter.
- `REPEAT_SECONDS` – Interval for repeating a held letter.

## 📊 Dataset Information

The project uses approximately **66,800 hand landmark samples** covering:

- A–Z alphabet signs
- Space gesture
- Delete gesture

**Dataset Source:** [SignBridge – EvaNathani](https://github.com/EvaNathani/SignBridge)

The dataset was built using the Kaggle [ASL Alphabet Dataset](https://www.kaggle.com/datasets/grassknoted/asl-alphabet).

MediaPipe extracts 21 hand landmarks, which are used for model training and prediction.

The dataset is downloaded locally into the `data/` directory during the first setup.

## ⚠️ Limitations

- Recognizes individual hand shapes rather than continuous sign language sentences.
- J and Z are recognized using hand shape only, although they normally involve movement.
- Real-world webcam accuracy may differ from dataset accuracy.
- Similar-looking signs such as A/E/M/N/S/T and U/V/R can be difficult to distinguish.
- Personal teaching mode can help improve recognition for individual cameras and hands.

The reported dataset accuracy is approximately 98%. Real-world recognition requires additional testing and personalization.

## 📁 Project Structure

```text
Sign-Language-Reader/
│
├── sign_reader.py
├── run.bat
├── requirements.txt
├── LICENSE
├── README.md
├── Sign Language Alphabet.png
├── error_log.txt
│
└── data/
    ├── keypoints/
    ├── personal.csv
    └── model.joblib
```

*The data directory and model files are generated during setup.*

## 🙌 Acknowledgements

- [MediaPipe](https://ai.google.dev/edge/mediapipe)
- [OpenCV](https://opencv.org/)
- [SignBridge Dataset](https://github.com/EvaNathani/SignBridge)
- [Kaggle ASL Alphabet Dataset](https://www.kaggle.com/datasets/grassknoted/asl-alphabet)

## 👨‍💻 Developer

**Sam Wilson**

AI & ML Developer | Python | Computer Vision | Machine Learning

GitHub: https://github.com/rsamwilson2323-cloud

---

⭐ If you find this project useful, consider giving the repository a star!

**Bringing communication closer through AI and computer vision.** 🤟
