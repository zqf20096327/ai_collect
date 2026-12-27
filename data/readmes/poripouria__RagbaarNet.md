# RagbaarNet

<p align="center">
	<img src="assets/logo/RagbaarIcon_Icon.png" alt="RagbaarNet Logo" width="280"/>
</p>

<p align="center"><strong>Real-Time Event-Driven Music Generation Platform</strong></p>

> Master's thesis project: real-time music generation based on driver visual perception in smart vehicles.

RagbaarNet is a research-oriented platform for transforming meaningful events into musical experiences. Its current focus is interpreting visual information from driving scenarios and mapping detected events to musical responses in real time, with support for other event-driven input modalities.

## Project Structure

```text
main.py                          Flask and Socket.IO entry point
modules/config.py                Runtime defaults, paths, and environment variables
modules/Platform/                Processor, channels, web UI, and MIDI output
modules/Detection/               ROI and input-event detection
modules/Models/Segmentation/     YOLO and SegFormer integration
modules/Models/Music/            LSTM music model code and metadata
modules/Music_Generator/         Musician facade and music clock
assets/                          Logos, icons, and UI screenshots
android/RagbaarNetPlatformApp/   Android WebView and telemetry client
Dataset/                         Training and evaluation datasets
```

## Architecture

![Architecture](assets/Architecture(EN).jpg)


## Interface

![RagbaarNet Platform UI](assets/ui/Platform-UI.png)

![RagbaarNet Telemetry](assets/ui/RagbaarTelemetry.png)


## Quick Start

Windows PowerShell, from the repository root:

```powershell
# Only needed if PowerShell blocks local script execution in this session.
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
.\ragbaarnet-env\Scripts\Activate.ps1
python -m pip install -r requirements.txt

# Optional runtime configuration
$env:RAGBAARNET_HOST = "0.0.0.0"
$env:RAGBAARNET_PORT = "5000"
$env:RAGBAARNET_TELEMETRY_PORT = "5500"
$env:RAGBAARNET_SEGMENTATION_MODEL = "yolo"       # yolo or segformer
$env:RAGBAARNET_AUDIO_BACKEND = "tone"            # tone, midi, or both
$env:RAGBAARNET_MIDI_PORT = "MIDI Port 1"         # LoopMIDI virtual cable name

python main.py
```

The model paths can be overridden with `RAGBAARNET_SEGMENTATION_MODEL_PATH` and `RAGBAARNET_SEGFORMER_PATH`; `RAGBAARNET_PROCESSING_MAX_SIDE` can limit processing resolution. For a LAN or Android client, use the computer's local IP instead of `localhost`.

### Running `main.py`

```text
python main.py [--host HOST] [--port PORT] [--debug] [--interval N]
```

- `--host`: interface to bind to; use `0.0.0.0` for LAN or Android access. Default: `0.0.0.0`.
- `--port`: processor and web UI port. Default: `5000`.
- `--debug`: enable verbose logging and processor debug mode.
- `--interval`: process every Nth driving frame. Default: `1`.

At startup, choose one processing channel (The channel is selected once per run and cannot be changed without restarting the server.):

- `1` - driving: video frames, segmentation, and ROI events
- `2` - typing: keyboard, mouse, and scroll events

Open `http://localhost:5000/ui/` for the main interface or `http://localhost:5000/ui2/` for the typing interface. The telemetry receiver listens on `http://localhost:5500/telemetry`.
