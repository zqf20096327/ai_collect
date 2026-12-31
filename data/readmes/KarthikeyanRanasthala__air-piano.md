# Air Piano

A standalone 5-finger desk piano for **Apple Watch Series 9 (45 mm)** (watchOS 11+, Swift 6, zero third-party Swift packages).

Rest your hand on any desk and tap thumb through pinky — each finger plays its own piano note straight out of the Watch speaker. No iPhone, no camera, no microphone, and no external hardware — just the Watch's **100 Hz** 3-axis accelerometer and gyroscope, a **267 KB** pure-Swift on-device classifier, and a custom lock-free **8-voice synthesizer**.

https://github.com/user-attachments/assets/ac7235f5-ca57-4118-90ae-c46993b70b1b

**[Watch the demo on X →](https://x.com/_iamkarthikeyan/status/2138570770901061777)**

---

## Evaluation & Cross-Posture Finding

![Air Piano 5-Finger Wrist IMU Evaluation](docs/air-piano-metrics.png)

Two full recorded sessions from an Apple Watch Series 9 (45 mm) are included in [`Archive/`](Archive/):

| Experiment | Dataset | Accuracy |
|---|---|---:|
| Run 1 posture (5-fold CV) | `Archive/run1-data` (152 taps) | **94.7%** (`144/152`) |
| Run 2 natural piano posture (5-fold CV, bundled model) | `Archive/run2-data` (156 taps) | **96.8%** (`151/156`) |
| Combined Run 1 + Run 2 (5-fold CV) | `308 taps` | **96.4%** (`297/308`) |
| Cross-posture (train Run 1 → test unseen Run 2) | `152 → 156 taps` | **63.5%** (`99/156`) |
| Cross-posture + ±22° synthetic 3D rotation aug | `152 → 156 taps` | **62.8%** |
| Cross-posture + 5 real calibration taps/finger | `20 random splits` | **93.1% mean** (`89.3%–96.2%`) |

Because hand shape alters how impact vibrations travel into the wrist (not just Watch angle), the bundled `FingerModel.json` is tuned for a specific wrist and hand posture. For best accuracy on your own Watch/wrist, record ~30 taps per finger in the built-in **Finger Lab** tab and re-export (or wait for the planned 15-second on-watch quick calibration).

---

## How It Works

watchOS doesn't expose individual finger tracking (Double Tap is a single OS-managed trigger, raw PPG is locked down, and `CMBatchedSensorManager`'s 800 Hz accelerometer delivers ~1-second batches — too delayed for live music). Air Piano runs entirely on `CMMotionManager`'s real-time **100 Hz** 6-axis IMU (`userAcceleration` + `rotationRate`):

- **Desk-tap detection (`AirPiano/Motion/MotionDSP.swift`)**: A high-pass transient/jerk detector catches light desk taps (`~0.04 g`), paired with a gyro rotation lockout (`> 0.65 rad/s` + 140 ms settle window) so turning or lifting your hand stays silent.
- **On-device 5-finger classifier (`AirPiano/Motion/FingerClassifier.swift`, `AirPiano/Motion/FingerModel.json`)**: On each tap, a 17-sample window (8 samples pre-onset, onset, 8 post-onset = **80 ms** acquisition wait) extracts 378 time, torque, and frequency features and evaluates a `StandardScaler` + 50/50 Logistic Regression & MLP `(64, 32)` ensemble exported as **267 KB** of JSON — pure Swift, zero Core ML runtime dependencies.
- **Lock-free 8-voice synthesizer (`AirPiano/Audio/VoiceBank.m`, `AirPiano/Audio/AudioOutput.swift`)**: Since watchOS omits `CoreMIDI` and `AVAudioUnitSampler`, playback runs through a real-time-safe C/Obj-C 4-partial additive wavetable synth (`AVAudioSourceNode`) with 3 patches (**Acoustic Piano**, **Electric Piano**, **Marimba**) and 4 scales (**Pentatonic**, **Major**, **Minor**, **Blues**).
- **Wrist-down playback (`AirPiano/Instrument.swift`)**: Uses `WKExtendedRuntimeSession` so sensing and audio stay alive when your forearm rests flat on a desk.

## Playing

- **5-Finger ML mode (default)**: Rest your hand comfortably on a desk and tap **Thumb, Index, Middle, Ring, or Pinky** to play individual scale notes directly off the Watch speaker.
- **Dynamics & controls**: Tap harder for louder notes, turn the **Digital Crown** to shift octaves (`C3`–`C6`), toggle **Chord** for triads, or use **Sustain** (also toggled via Series 9/SE 3 **Double Tap**).
- **Sound & Feel** *(swipe left)*: Switch patches, scales, tap sensitivity (with a live `Tap / Thr` g-force readout), or switch input between **5-Finger ML** and **Wrist Roll**.
- **Finger Lab** *(swipe left twice)*: Record labeled 32-sample 100 Hz 6-axis tap windows directly on the Watch to train a model for your own wrist.

## Project Structure

```text
AirPiano/
├── Audio/
│   ├── VoiceBank.m             # Lock-free C/Obj-C 8-voice additive synth
│   └── AudioOutput.swift       # AVAudioEngine + AVAudioSourceNode wrapper
├── Motion/
│   ├── MotionInput.swift       # 100 Hz CMDeviceMotion stream
│   ├── MotionDSP.swift         # Jerk tap onset detector + gyro rotation lockout
│   ├── FingerClassifier.swift  # Pure-Swift 378-feature extractor + LR/MLP inference
│   ├── FingerModel.json        # Bundled 267 KB Run 2 model weights
│   └── FingerLab.swift         # On-watch labeled 32-sample tap recorder
├── Instrument.swift            # State, WKExtendedRuntimeSession & audio/motion wiring
├── Music.swift                 # Scales, octaves, chord triads, MIDI/Hz math
└── Views/                      # SwiftUI Play, Sound & Feel, and Finger Lab pages
Archive/                        # Raw Run 1 (152) & Run 2 (156) tap datasets + models
train_finger_model.py           # Cross-validation & model/window benchmarks
export_finger_model.py          # Trains ensemble & exports FingerModel.json + golden tests
mise.toml                       # Python 3.12 + uv toolchain and test/train/export tasks
```

## Run on Your Apple Watch

Requires Xcode 27.3+ and an Apple Watch running watchOS 11+ (tested on Series 9 45 mm; works on SE 3 / S10 and other watchOS 11+ models with a 100 Hz IMU & speaker).

### Via Xcode
1. Open `AirPiano.xcodeproj` and select the **AirPiano** scheme.
2. In **Xcode → Settings → Accounts**, sign in with your Apple Account (a free Personal Team works). Under **AirPiano → Signing & Capabilities**, select your team and set a unique bundle identifier if needed.
3. Enable **Developer Mode** on your paired iPhone and Apple Watch, select your Watch as the run destination, and press **⌘R**.

### Via CLI (`xcodebuild` + `devicectl`)
```sh
xcodebuild -project AirPiano.xcodeproj -scheme AirPiano \
  -destination 'id=<WATCH_UDID>' \
  -configuration Debug \
  -derivedDataPath ./build-device \
  DEVELOPMENT_TEAM=<YOUR_TEAM_ID> \
  PRODUCT_BUNDLE_IDENTIFIER=com.<yourname>.airpiano.watchkitapp \
  -allowProvisioningUpdates \
  -allowProvisioningDeviceRegistration \
  build

xcrun devicectl device install app --device <WATCH_UUID> \
  ./build-device/Build/Products/Debug-watchos/AirPiano.app

xcrun devicectl device process launch --device <WATCH_UUID> \
  com.<yourname>.airpiano.watchkitapp
```

## Train & Export for Your Own Wrist

1. Record ~30 taps per finger in **Finger Lab** on your Watch.
2. Pull the JSON recordings off the Watch over Wi-Fi:
   ```sh
   xcrun devicectl device copy from --device <WATCH_UUID> \
     --domain-type appDataContainer \
     --domain-identifier com.<yourname>.airpiano.watchkitapp \
     --source Documents/FingerLab \
     --destination ./FingerLabData
   ```
3. Benchmark and export a new `AirPiano/Motion/FingerModel.json` + golden test fixtures (`AirPianoTests/FingerGolden.json`):
   ```sh
   uv run --python 3.12 --with numpy --with scipy --with scikit-learn \
     python train_finger_model.py --data ./FingerLabData

   uv run --python 3.12 --with numpy --with scipy --with scikit-learn \
     python export_finger_model.py --data ./FingerLabData
   ```
   *(If you use [mise](https://mise.jdx.dev), `mise.toml` pins Python 3.12 + `uv` and exposes `mise run train`, `mise run export`, and `mise run test` — override the dataset with `DATA_DIR=./FingerLabData`.)*
4. Rebuild and install onto your Watch.

## Tests

```sh
xcodebuild -project AirPiano.xcodeproj -scheme AirPiano \
  -destination 'platform=watchOS Simulator,name=Apple Watch Series 9 (45mm)' \
  -parallel-testing-enabled NO build test
```

Unit tests cover scale/chord mapping, wrist-roll hysteresis, desk-tap jerk detection & gyro lockout, haptic blanking, real-time `AVAudioEngine` rendering, Finger Lab JSON recording, and `< 0.001` probability parity between Python (`scikit-learn`) and Swift (`FingerClassifier`).

## License

[MIT](LICENSE)
