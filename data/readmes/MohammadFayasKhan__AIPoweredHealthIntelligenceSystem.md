<div align="center">

# AI Powered Health Intelligence System 🩺✨

**An end-to-end, multimodal Health Intelligence, Computer Vision Wellness & Clinical Hybrid RAG platform unifying live NodeMCU ESP8266 physiological telemetry, ESP32-CAM / Webcam Facial Expression & EAR Drowsiness analysis, dynamic Grad-CAM explainability, 6-Agent LangGraph wellness orchestration, and ONEE proactive voice assistance.**

[![Live Azure](https://img.shields.io/badge/Live_Deployment-Azure_Central_India-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)](https://aipoweredhealthintelligencesystem-fmedfcdwajdnfmac.centralindia-01.azurewebsites.net)
[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=flat-square&logo=python&logoColor=white)](https://python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Computer Vision](https://img.shields.io/badge/Health_Vision-YOLO_+_MediaPipe_+_Grad--CAM-1f150c?style=flat-square)](backend/app/vision/)
[![Hybrid RAG](https://img.shields.io/badge/Hybrid_RAG-BM25_+_FAISS_RRF-412d15?style=flat-square)](backend/app/rag/)
[![Clinical NLP](https://img.shields.io/badge/Clinical_NLP-BiLSTM_+_DistilBERT_+_NER-ee4c2c?style=flat-square&logo=pytorch&logoColor=white)](backend/app/nlp/)
[![LangGraph](https://img.shields.io/badge/Orchestration-6--Agent_Wellness_Flow-7c3aed?style=flat-square)](backend/app/vision/multi_agent.py)
[![Voice AI](https://img.shields.io/badge/Voice_Companion-Fish_Audio_+_Groq_Whisper-000000?style=flat-square)](backend/app/services/)
[![Pytest](https://img.shields.io/badge/Backend_Tests-54_Passing-22c55e?style=flat-square&logo=pytest&logoColor=white)](tests/)
[![Frontend](https://img.shields.io/badge/Frontend_Tests-15_Passing-22c55e?style=flat-square&logo=nodedotjs&logoColor=white)](frontend/test_frontend.js)
[![Docker](https://img.shields.io/badge/Docker-Production_Ready-2496ED?style=flat-square&logo=docker&logoColor=white)](Dockerfile)
[![License](https://img.shields.io/badge/License-MIT-22c55e?style=flat-square)](LICENSE)

<br/>

<img src="pics/logo.png" alt="AI Powered Health Intelligence System" width="120" />

<p align="center">
  <a href="https://aipoweredhealthintelligencesystem-fmedfcdwajdnfmac.centralindia-01.azurewebsites.net"><b>🌐 Live Azure App: aipoweredhealthintelligencesystem...azurewebsites.net</b></a> &nbsp;•&nbsp;
  <a href="docs/ARCHITECTURE.md"><b>🏛️ Architecture</b></a> &nbsp;•&nbsp;
  <a href="docs/VISION_MODEL_TRAINING_REPORT.md"><b>📊 Model Report</b></a> &nbsp;•&nbsp;
  <a href="docs/DEPLOYMENT_AND_OPERATIONS.md"><b>🚀 Deployment Guide</b></a>
</p>

<p align="center"><em>Real IoT hardware vitals, calibrated Computer Vision overlays, Grad-CAM attribution, clinical guideline RAG, and live voice intelligence in one unified 4-tab workspace</em></p>

</div>

> **🌐 Live Production Deployment (Azure App Service):** [https://aipoweredhealthintelligencesystem-fmedfcdwajdnfmac.centralindia-01.azurewebsites.net](https://aipoweredhealthintelligencesystem-fmedfcdwajdnfmac.centralindia-01.azurewebsites.net)  
> **💻 Source Repository:** [https://github.com/MohammadFayasKhan/AIPoweredHealthIntelligenceSystem](https://github.com/MohammadFayasKhan/AIPoweredHealthIntelligenceSystem)  
> **Real sensors. Opt-in privacy. Zero fabricated diagnostics.**  
> Physiological vitals (`HW-227` optical heart rate, `GY-906` skin IR temperature, `DHT11` ambient microclimate) stay cleanly separated from opt-in facial expression & eye-openness cues (`YOLOv8n-cls`/`YOLO11n-cls` + `MediaPipe FaceLandmarker`), while all raw camera frames remain strictly in-memory ephemeral with 1-click 24h wipe controls.

---

## 🏛️ Platform Specifications & Architecture Matrix

| Specification Parameter | Platform Standard |
| :--- | :--- |
| **Project Title** | **AI Powered Health Intelligence System** |
| **Live Azure Deployment** | **[`aipoweredhealthintelligencesystem-fmedfcdwajdnfmac.centralindia-01.azurewebsites.net`](https://aipoweredhealthintelligencesystem-fmedfcdwajdnfmac.centralindia-01.azurewebsites.net)** |
| **IoT Sensor Hardware** | **NodeMCU ESP8266 (`HW-227` PPG Pulse, `GY-906 MLX90614` IR Temp, `DHT11`, `16x2 I2C LCD`) + `ESP32-CAM` (`OV2640`)** |
| **Frontend Workspace** | **4-Tab SPA (`Dashboard`, `NLP Chatbot`, `RAG`, `Health Vision`) with Fixed-Left / Scrollable-Right Split Grid & Light/Dark Themes** |
| **Face & Landmark Localization** | **MediaPipe 478-Point `FaceLandmarker` (15.57 ms CPU) + OpenCV Haar Cascade Fallback** |
| **Frame-Level FER Classifiers** | **Calibrated `YOLOv8n-cls` (`66.23%` Top-1, `0.6330` Macro-F1, `T=1.367`) & `YOLO11n-cls` (`0.0133` ECE, `0.9149` OvR AUC)** |
| **Temporal & Supplementary CV** | **Actor-Disjoint `TemporalCNNLSTM` (CREMA-D 8-frame clips) + Subject-Disjoint `MobileNetV2` Hand Posture (`89.44%`)** |
| **Drowsiness Estimation** | **Mathematical 6-Point Eye Aspect Ratio (EAR, threshold `0.21`) + Sustained Closure Streak Tracking (`0.02 ms`)** |
| **Visual Explainability (XAI)** | **Dynamic Deepest-Conv `Grad-CAM` (`model.9.conv.conv`, 20 to 38 ms) + Adjustable Heatmap Blend & Class Selector** |
| **Wellness Orchestration** | **Automatic 6-Agent `LangGraph` Workflow (Emotion Averaging, Interruption Check, RAG Suggestion, Execution, Monitor, Exit)** |
| **Voice Companion (`ONEE`)** | **Zero-Delay Sentence-Streaming TTS (`Fish Audio s3-pro` + `Groq Orpheus` fallback) + `Groq Whisper` VAD Mic Barge-In** |
| **Clinical Hybrid RAG & NLP** | **BM25 + `all-MiniLM-L6-v2` FAISS RRF (`MRR 1.00`, `NDCG@k 0.8843`) + BiLSTM-Attention & DistilBERT Intent + Clinical NER (`0.9836` F1)** |
| **Persistence & Privacy** | **SQLite (WAL Mode) for Telemetry/Alerts/RAG + Ephemeral 16-Entry RAM Cache for Vision Frames + 24h Auto-Expiry & Wipe** |
| **Automated Test Coverage** | **54 Backend Tests (`Pytest`) + 15 Frontend Unit & Architecture Tests (`Node Test Runner`) = 69 Verified Checks** |

---

## 🔬 System Demonstrations & In-Field Results

<div align="center">
  <h3>Edge Hardware Node & Live Azure System Deployment</h3>
  <table border="0" width="100%" cellspacing="12" cellpadding="0">
    <tr>
      <td width="50%" align="center" valign="top">
        <img src="pics/Pic1_Hardware_Node_Overview.jpg" alt="AI Powered Health Intelligence System Live Hardware and Dashboard" width="100%" style="border-radius: 10px; box-shadow: 0 6px 20px rgba(0,0,0,0.15);" />
        <br/><br/>
        <em><b>Figure 1: Live Hardware Node & Azure Health Vision Workspace</b><br/>Physical breadboard station running alongside the live Azure-deployed Health Vision console with synchronous MediaPipe face localization, eye landmarks, and ONEE companion feedback.</em>
      </td>
      <td width="50%" align="center" valign="top">
        <img src="pics/Pic2_Hardware_Node_Closeup.jpg" alt="Hardware Rig Closeup with NodeMCU ESP8266, ESP32-CAM, LCD and Sensors" width="100%" style="border-radius: 10px; box-shadow: 0 6px 20px rgba(0,0,0,0.15);" />
        <br/><br/>
        <em><b>Figure 2: Embedded Multimodal Sensor Node Architecture</b><br/>Close-up of NodeMCU ESP8266, top-mounted ESP32-CAM (OV2640), 16x2 I2C LCD display, HW-227 optical PPG pulse sensor, GY-906 (MLX90614) non-contact IR thermopile, and DHT11 module.</em>
      </td>
    </tr>
  </table>
</div>

<br/>

<div align="center">
  <h3>Real-Time Browser Webcam Analysis & ONEE Voice Companion</h3>
  <table border="0" width="100%" cellspacing="12" cellpadding="0">
    <tr>
      <td width="50%" align="center" valign="top">
        <img src="pics/Pic3_Health_Vision_Live_Webcam.png" alt="Live Browser Webcam Inference and Synchronized Canvas Overlays" width="100%" style="border-radius: 10px; box-shadow: 0 6px 20px rgba(0,0,0,0.15);" />
        <br/><br/>
        <em><b>Figure 3: Real-Time Webcam Capture & Synchronized Overlays</b><br/>Opt-in live browser stream with calibrated MediaPipe face bounding box, 6-point eye landmarks, live EAR reading, 7-class probability bars, and temporal CNN-LSTM sequence tracking.</em>
      </td>
      <td width="50%" align="center" valign="top">
        <img src="pics/Pic4_ONEE_Voice_Companion_Interaction.png" alt="ONEE Proactive Wellness Companion Speaking Live via Fish Audio" width="100%" style="border-radius: 10px; box-shadow: 0 6px 20px rgba(0,0,0,0.15);" />
        <br/><br/>
        <em><b>Figure 4: ONEE Proactive Voice Companion & Sensor Sync</b><br/>ONEE speaking live via Fish Audio with procedural avatar animation, contextual check-ins linking eye openness cues alongside synced IoT vitals (78 BPM / 32.2 C), and instant mic barge-in.</em>
      </td>
    </tr>
  </table>
</div>

<br/>

<div align="center">
  <h3>Wireless ESP32-CAM Video Stream & Multimodal Intelligence Hub</h3>
  <table border="0" width="100%" cellspacing="12" cellpadding="0">
    <tr>
      <td width="50%" align="center" valign="top">
        <img src="pics/Pic5_ESP32_CAM_Live_Stream.png" alt="ESP32-CAM Live Hardware Stream Feeding Azure Health Vision" width="100%" style="border-radius: 10px; box-shadow: 0 6px 20px rgba(0,0,0,0.15);" />
        <br/><br/>
        <em><b>Figure 5: Live ESP32-CAM Hardware Stream Over WebSocket Gateway</b><br/>Physical ESP32-CAM OV2640 streaming live frames into Azure Health Vision while both optical CV inference (`MediaPipe 95%`, `EAR 0.31`) and ESP8266 vitals (`84 BPM`, `33.4 C`) run in parallel.</em>
      </td>
      <td width="50%" align="center" valign="top">
        <img src="pics/Pic6_Multimodal_Intelligence_Hub.png" alt="Multimodal Intelligence Hub Uniting CV, IoT, Alerts and Hybrid RAG" width="100%" style="border-radius: 10px; box-shadow: 0 6px 20px rgba(0,0,0,0.15);" />
        <br/><br/>
        <em><b>Figure 6: Multimodal Intelligence Hub (CV + IoT + Alerts + Hybrid RAG)</b><br/>Real-time synthesis panel connecting camera expression/EAR cues, live ESP8266 sensor telemetry, active physiological alerts, preventive ergonomic suggestions, and cited Hybrid RAG clinical passages (`[C1]`, `[C2]`).</em>
      </td>
    </tr>
  </table>
</div>

<br/>

<div align="center">
  <h3>Dynamic Grad-CAM Explainability & 6-Agent LangGraph Workflow</h3>
  <table border="0" width="100%" cellspacing="12" cellpadding="0">
    <tr>
      <td width="50%" align="center" valign="top">
        <img src="pics/Pic7_GradCAM_And_EAR_Inspector.png" alt="Dynamic Layer Grad-CAM Attribution and Mathematical EAR Eye Inspector" width="100%" style="border-radius: 10px; box-shadow: 0 6px 20px rgba(0,0,0,0.15);" />
        <br/><br/>
        <em><b>Figure 7: Dynamic Grad-CAM Attribution & 6-Point EAR Inspector</b><br/>Four-panel explainability breakdown showing extracted face crop, normalized model input, raw Grad-CAM saliency extracted dynamically from `model.9.conv.conv`, blended attribution overlay, and geometric 6-point EAR eye inspection.</em>
      </td>
      <td width="50%" align="center" valign="top">
        <img src="pics/Pic8_LangGraph_6Agent_Orchestration.png" alt="Automatic 6-Agent LangGraph Wellness Orchestration Panel" width="100%" style="border-radius: 10px; box-shadow: 0 6px 20px rgba(0,0,0,0.15);" />
        <br/><br/>
        <em><b>Figure 8: Autonomous 6-Agent LangGraph Wellness Orchestration</b><br/>Event-driven 6-agent workflow automatically aggregating quality-gated observations, checking focus/cooldown policies, generating non-diagnostic activity suggestions with Approve/Skip controls, and logging cycle history.</em>
      </td>
    </tr>
  </table>
</div>

<br/>

<div align="center">
  <h3>Live IoT Physiological Dashboard & Physical PPG Heart-Rate Capture</h3>
  <table border="0" width="100%" cellspacing="12" cellpadding="0">
    <tr>
      <td width="50%" align="center" valign="top">
        <img src="pics/Pic9_IoT_Telemetry_Dashboard.png" alt="IoT Dashboard with Fixed Sensor Panel and Explainable Alerts" width="100%" style="border-radius: 10px; box-shadow: 0 6px 20px rgba(0,0,0,0.15);" />
        <br/><br/>
        <em><b>Figure 9: Live IoT Telemetry Console & Explainable Alert Engine</b><br/>Fixed-left 2x2 live sensor panel (`HW-227`, `GY-906`, `DHT11`) paired with signal reliability gauge, plain-language vitals context, and hysteresis-protected alerts featuring `Why it triggered`, actionable checklists, and 1-click `Ask Chatbot`.</em>
      </td>
      <td width="50%" align="center" valign="top">
        <img src="pics/Pic10_Live_Heart_Rate_HW227.jpg" alt="Real Fingertip PPG Measurement Displaying Live BPM on 16x2 LCD" width="100%" style="border-radius: 10px; box-shadow: 0 6px 20px rgba(0,0,0,0.15);" />
        <br/><br/>
        <em><b>Figure 10: Real-Time HW-227 Optical PPG Acquisition & 16x2 LCD Readout</b><br/>Live 100 Hz adaptive PPG beat detection showing `HEART RATE OK 82 BPM LIVE` on the hardware 16x2 LCD while streaming HTTPS telemetry to the Azure dashboard and ESP32-CAM vision pane simultaneously.</em>
      </td>
    </tr>
  </table>
</div>

<br/>

<div align="center">
  <h3>Zero-Delay Voice RAG Chatbot & Clinical NLP Evaluation Lab</h3>
  <table border="0" width="100%" cellspacing="12" cellpadding="0">
    <tr>
      <td width="50%" align="center" valign="top">
        <img src="pics/Pic11_NLP_Voice_RAG_Chatbot.png" alt="Zero-Delay Sentence-Streaming Health RAG Voice Chatbot" width="100%" style="border-radius: 10px; box-shadow: 0 6px 20px rgba(0,0,0,0.15);" />
        <br/><br/>
        <em><b>Figure 11: Zero-Delay Sentence-Streaming Health RAG Chatbot</b><br/>Context-aware conversational assistant formatting structured sensor summaries alongside inline clinical evidence, streaming Sentence 1 directly to Fish Audio TTS while generating subsequent paragraphs with instant mic interruption.</em>
      </td>
      <td width="50%" align="center" valign="top">
        <img src="pics/Pic12_Hybrid_RAG_Clinical_NLP_Lab.png" alt="Hybrid BM25+FAISS RAG Retriever and Clinical NLP Lab Visualization" width="100%" style="border-radius: 10px; box-shadow: 0 6px 20px rgba(0,0,0,0.15);" />
        <br/><br/>
        <em><b>Figure 12: Hybrid BM25 + FAISS RAG Inspector & Clinical NLP Lab</b><br/>Transparent retrieval inspector exposing exact Rerank/Dense/BM25 scores (`0.7555`), PDF/Markdown document ingestion, BiLSTM-Attention & DistilBERT intent evaluators, Clinical NER, and interactive 2D PCA/t-SNE embedding visualization.</em>
      </td>
    </tr>
  </table>
</div>

---

## 📖 Overview

The **AI Powered Health Intelligence System** unifies **real embedded physiological telemetry**, **computer vision wellness observation**, **clinical hybrid RAG**, **NLP diagnostics**, and **proactive two-way voice AI** into one cohesive full-stack application.

Instead of displaying raw noisy sensor numbers, hallucinating medical diagnoses, or isolating computer vision from physiological readings, every stream passes through deterministic validation, privacy controls, and explainable synthesis:

1. **Real Edge Hardware Telemetry (`NodeMCU ESP8266` + `ESP32-CAM`):** Streams heart rate (`HW-227`), non-contact skin IR temperature (`GY-906 MLX90614`), ambient room climate (`DHT11`), and `16x2 I2C LCD` readouts over BearSSL HTTPS directly to Azure, alongside live `ESP32-CAM` OV2640 video frames via WebSocket (`SPRV`/`SCAP`).
2. **Opt-In Multi-Stage Computer Vision (`Health Vision`):** Captures from Browser Webcam, Image Upload, or ESP32-CAM; validates brightness/blur quality; localizes faces via **MediaPipe 478-point `FaceLandmarker`** (with OpenCV Haar fallback); classifies 7 facial expressions using calibrated **`YOLOv8n-cls`/`YOLO11n-cls`** with confidence abstention; tracks rolling 16-frame sequences via **`TemporalCNNLSTM`**; and calculates exact mathematical **Eye Aspect Ratio (EAR)**.
3. **Genuine Dynamic-Layer `Grad-CAM` Explainability:** Hooks directly onto the deepest spatial convolutional layer (`model.9.conv.conv`) to render extracted face crops, normalized inputs, raw class-activation maps, and blended heatmaps on demand without faking attribution.
4. **Autonomous 6-Agent `LangGraph` Wellness Orchestration:** Automatically evaluates aggregated observation windows, checks user consent/Focus Mode/cooldowns, generates contextual suggestions grounded in Hybrid RAG + live vitals, and lets **ONEE** (the proactive voice companion) gently check in.
5. **Hybrid Medical RAG & Clinical NLP Lab:** Fuses dense `all-MiniLM-L6-v2` FAISS retrieval with BM25 via Reciprocal Rank Fusion (`RRF`), inline `[C1]` source citations, negation-aware Clinical NER (`0.9836` F1), BiLSTM-Attention & DistilBERT intent classifiers, transformer attention inspection, and 2D PCA/t-SNE projections.
6. **Zero-Delay Streaming Voice Architecture:** Dispatches Sentence 1 directly to `Fish Audio s3-pro` (with automatic `Groq Orpheus` fallback) mid-stream while Groq Whisper VAD listens for natural speech barge-in.

---

## 🌟 Core Features

### 1. Multi-Stage Explainable Computer Vision Pipeline

Every analyzed frame executes an inspectable, stage-tracked pipeline rather than sending blind whole-frame images to a classifier:

```mermaid
flowchart LR
    A["📷 Frame Input<br/>(Webcam / ESP32 / Upload)"] --> B["🔍 Quality Gate<br/>(16 MP Guard · Blur · Luma)"]
    B --> C["🎯 Face Localization<br/>(MediaPipe 478-pt / Haar)"]
    C --> D["😶 Expression Cue<br/>(YOLOv8n-cls · T=1.37 · Abstain < 0.40)"]
    C --> E["👁️ Mathematical EAR<br/>(6-pt Eye Geometry · 0.21 Threshold)"]
    D --> F["⏱️ Temporal Sequence<br/>(CNN-LSTM 8/16-Frame Buffer)"]
    D --> G["🔥 Grad-CAM XAI<br/>(Deepest Conv Layer Attribution)"]
    E --> H["🤖 6-Agent Wellness<br/>(LangGraph Orchestrator)"]
    F --> H
    H --> I["🎙️ ONEE Companion &<br/>Multimodal RAG Hub"]

    classDef input fill:#1f150c,stroke:#e1dcc9,stroke-width:1px,color:#e1dcc9;
    classDef proc fill:#412d15,stroke:#e1dcc9,stroke-width:1px,color:#ffffff;
    classDef xai fill:#7c3aed,stroke:#c4b5fd,stroke-width:1px,color:#ffffff;
    classDef agent fill:#0f766e,stroke:#5eead4,stroke-width:1px,color:#ffffff;
    classDef final fill:#000000,stroke:#e1dcc9,stroke-width:1.5px,color:#e1dcc9;

    class A,B input;
    class C,D,E,F proc;
    class G xai;
    class H agent;
    class I final;
```

- **Strict Face-First Grounding:** Never sends raw uncropped webcam frames to the classifier without localization (`MediaPipe` or `OpenCV Haar`). Stale detections are prevented via monotonic `frame_seq_id` checks on synced canvas overlays.
- **Calibrated Confidence & Abstention:** Post-training temperature scaling (`T=1.367` on `YOLOv8n-cls`, `T=1.2395` on `YOLO11n-cls`) improves Selective Accuracy to `67.77%` at default `conf >= 0.40` (vs guessing low-confidence predictions), labeling ambiguous frames honestly as `UNCERTAIN`.
- **Separate Temporal Class Ontology:** Keeps CREMA-D 6-class `TemporalCNNLSTM` sequence predictions cleanly separated from FER-2013 7-class frame predictions and requires genuine temporal buffers (never inferred on single uploaded photos).
- **On-Demand Dynamic `Grad-CAM`:** Computes forward activations and backward gradients on `model.9.conv.conv` (`[1, 1280, 4, 4]`) on demand so live webcam FPS stays high (~`56.6 ms` total server inference without Grad-CAM, `20 to 38 ms` when explaining a snapshot).

---

### 2. Automatic 6-Agent LangGraph Wellness Orchestration & `ONEE` Voice Companion

- **Event-Driven 6-Agent Workflow (`backend/app/vision/multi_agent.py`):**
  1. **Emotion Averaging Agent:** Aggregates quality-filtered facial expression and EAR observations across valid temporal intervals without triggering redundantly on every raw frame.
  2. **Interruption Check Agent:** Verifies opt-in consent, active camera state, Focus / Busy Mode toggle, quiet preferences, and recommendation cooldown windows.
  3. **Recommendation Generation Agent:** Invokes Groq LLM + existing `HybridRetriever` (BM25 + FAISS RRF) alongside timestamp-aligned IoT vitals (`<= 120s` delta) to draft concise non-diagnostic suggestions.
  4. **Task Execution Agent:** Launches approved app-level wellness actions (recovery timers, guided box breathing, neck/shoulder resets).
  5. **App Monitor Agent:** Tracks user acceptance, skips, dismissals, or feedback (`Helpful` / `Expression Wrong`).
  6. **Exit Action Agent:** Safely resets transient workflow cycle state while preserving minimal non-identifiable audit summaries.
- **ONEE Proactive Companion (`frontend/onee_companion.js`):** Procedural animated companion seamlessly embedded into Health Vision, sharing the live `Fish Audio s3-pro` + `Groq Orpheus` TTS pipeline and `Groq Whisper` VAD microphone with strict single-speaker coordination between `NLP Chatbot` and `Health Vision`.

---

### 3. NodeMCU ESP8266 Physiological Sensing & Explainable Alert Engine

- **Dedicated Software-I2C Bus Isolation:** Separates `GY-906` MLX90614 (`D2/D1` at 50 kHz SMBus) from `16x2 I2C LCD` (`D6/D7`) so display updates never lock sensor polling, alongside `A0` 100 Hz adaptive PPG beat detection (`HW-227`) and `D5` ambient monitoring (`DHT11`).
- **Last-Held Persistence & Outlier Filtering:** Rolling median + EMA filters suppress wiring spikes; lifting a finger preserves the last valid `HR` reading with an honest `LAST HELD` status rather than dropping to blank `--`.
- **Hysteresis-Protected Explainable Alerts:** Distinguishes `WARNING` vs `CRITICAL`, prevents flapping via hysteresis margins, explains *why* each alert triggered in plain English, provides safe action checklists (e.g., reminding users that `GY-906` measures peripheral skin IR temp, not core fever), and offers 1-click **Ask Chatbot** handoff.

---

### 4. Hybrid Medical RAG & Interactive Clinical NLP Lab

- **BM25 + Dense FAISS with Reciprocal Rank Fusion (`RRF`):** Combines `sentence-transformers/all-MiniLM-L6-v2` semantic vectors with BM25 exact clinical term scoring (`MRR 1.00`, `Recall@k 0.8571`, `NDCG@k 0.8843`) across pre-indexed WHO & clinical reference manuals plus live PDF/Markdown/TXT uploads.
- **Zero-Hallucination Citation Grounding:** Tracks source document titles, hierarchical section headings, and page spans for inline clickable `[C1]`, `[C2]` verification badges.
- **Live Clinical NLP Laboratory (`RAG` Tab):** Interactive inspection of TF-IDF preprocessing, 9-class intent classification (`BiLSTM-Attention` & `DistilBERT`), negation-aware Clinical NER (`Precision 1.00`, `F1 0.9836`), transformer self-attention heatmaps, extractive vs Seq2Seq summarization (`ROUGE`), decoding strategy comparisons, and 2D PCA / t-SNE corpus projections.

---

### 5. Zero-Delay Live Voice Architecture & Clinical Safety Guardrails

- **Sentence-Streaming Audio Pipelining:** Splits incoming SSE tokens at natural sentence boundaries and dispatches Sentence 1 directly to `Fish Audio s3-pro` (auto-falling back to `Groq Orpheus`) while streaming Sentence 2+ in parallel, eliminating 5 to 8 second TTS dead air.
- **Clinical Emergency & Diagnosis Guardrails:** Detects acute emergency expressions (e.g., crushing chest pain, unconsciousness, severe breathing difficulty) and personalized prescription requests with immediate escalation guidance rather than speculative advice (`87.5%` / `14/16` safety benchmark verified across adversarial red-team test cases).

---

## 🏗️ Complete System Architecture

```mermaid
flowchart TB
    subgraph EDGE["🔌 EDGE HARDWARE & CAMERA SOURCES"]
        direction LR
        E1["NodeMCU ESP8266<br/>HW-227 PPG · GY-906 IR · DHT11 · 16x2 LCD"]
        E2["ESP32-CAM OV2640<br/>WebSocket SPRV Preview & SCAP Snapshots"]
        E3["Browser Webcam & Uploads<br/>Opt-In MediaStream & Photo Decoder"]
    end

    subgraph FRONTEND["🖥️ 4-TAB WEB WORKSPACE (Vanilla HTML5 · CSS3 · ES6 · Chart.js)"]
        direction LR
        F1["📊 Dashboard<br/>Fixed-Left 2x2 Vitals · Signal Reliability · Explainable Alerts"]
        F2["💬 NLP Chatbot<br/>SSE Streaming · Inline [C1] Citations · Zero-Delay Voice + VAD"]
        F3["📚 Hybrid RAG & NLP Lab<br/>BM25+FAISS Search · Upload · BiLSTM/DistilBERT · PCA/t-SNE"]
        F4["👁️ Health Vision & ONEE<br/>Live Overlays · Grad-CAM · EAR · 6-Agent Workflow · Companion"]
    end

    subgraph BACKEND["⚡ FASTAPI PRODUCTION BACKEND (Azure App Service · Python 3.11+)"]
        direction LR
        B1["IoT & Alert Engine<br/>Rolling Median + EMA · Hysteresis Rules · Live WS Push"]
        B2["Health Vision Engine<br/>MediaPipe · YOLOv8n/11n-cls · Temporal CNN-LSTM · Grad-CAM"]
        B3["6-Agent Wellness Graph<br/>LangGraph Window Aggregator · Policy Check · Cooldowns"]
        B4["Hybrid RAG & NLP Core<br/>BM25 + FAISS RRF · BiLSTM-Attn · DistilBERT · Clinical NER"]
        B5["Voice & LLM Router<br/>Groq LLM · Groq Whisper STT · Fish Audio s3-pro / Orpheus TTS"]
    end

    subgraph STORAGE["🔒 PERSISTENCE & EPHEMERAL PRIVACY BOUNDARY"]
        direction LR
        S1[("SQLite (WAL Mode)<br/>Telemetry · Alerts · RAG Chunks · Chats · Online Backup")]
        S2[("FAISS Vector Index<br/>Dense 384-d MiniLM Embeddings")]
        S3["Ephemeral Vision RAM Cache<br/>Bounded 16-Entry LRU · Zero Raw Frames on Disk · 24h Auto-Wipe"]
    end

    EDGE -->|"HTTPS TLS / WebSocket (/api/v1/*)"| BACKEND
    BACKEND <-->|"REST · SSE · WebSockets"| FRONTEND
    BACKEND <--> STORAGE

    classDef edgeBox fill:#1f150c,stroke:#e1dcc9,stroke-width:1.5px,color:#e1dcc9;
    classDef uiBox fill:#412d15,stroke:#e1dcc9,stroke-width:1.5px,color:#ffffff;
    classDef apiBox fill:#0f172a,stroke:#38bdf8,stroke-width:1.5px,color:#f8fafc;
    classDef storeBox fill:#064e3b,stroke:#34d399,stroke-width:1.5px,color:#ecfdf5;

    class E1,E2,E3 edgeBox;
    class F1,F2,F3,F4 uiBox;
    class B1,B2,B3,B4,B5 apiBox;
    class S1,S2,S3 storeBox;
```

---

## 📊 Verified Model Performance & Benchmarks

All models are evaluated independently on strict untouched or actor/subject-disjoint splits without cherry-picking or cross-mapping incompatible label sets:

### A. Computer Vision & Wellness Models (`data/vision/models/registry_manifest.json`)

| Model | Architecture | Dataset & Split Protocol | Top-1 Acc | Balanced Acc | Macro-F1 | Additional Verified Metrics |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| **FER Primary** | `YOLOv8n-cls` (128x128) | `msambare/fer2013` (7-class, dedup `n=7,092` test) | **66.23%** | **62.93%** | **0.6330** | Calibrated ECE `0.0141` (`T=1.367`), `6.16 ms` M1 CPU |
| **FER Calibration Alt** | `YOLO11n-cls` (128x128) | `msambare/fer2013` (7-class, dedup `n=7,092` test) | 65.89% | 61.07% | 0.6165 | Lowest ECE **`0.0133`** (`T=1.2395`), **`0.9149`** OvR AUC |
| **FER Fallback CNN** | `PaperGrayscaleCNN` (48x48) | `msambare/fer2013` (`n=7,178` test) | 44.93% | 42.45% | 0.3907 | `1.29 MB` pure-PyTorch container fallback, `8.54 ms` |
| **Temporal Video** | `TemporalCNNLSTM` | `CREMA-D` (6-class, **actor-disjoint** `n=450` clips) | 49.78% | 48.65% | 0.4808 | `0.55 ms/seq`, `T=1.5618`, Val Macro-F1 `0.5474` |
| **Hand Posture** | `MobileNetV2` | `LeapGestRecog` (10-class, **subject-disjoint** `08-09`) | **89.44%** | **89.44%** | **0.8918** | Optional supplementary gesture / posture module |
| **Eye Expression** | `EyeEmotionCNN` | `DIU Eye Emotion` (6-class, dedup `n=62` test) | 50.00% | 49.96% | 0.5053 | Confirms 6-pt EAR geometry (`0.21` threshold) as primary |

> **Selective Abstention Trade-Off (`YOLO11n-cls`, `T=1.2395`):** Default threshold `conf >= 0.40` preserves `85.91%` coverage while lifting selective accuracy to **`67.77%`**; `conf >= 0.60` lifts selective accuracy to **`81.28%`** (`53.38%` coverage). Full stress-test results (low-light, blur, JPEG `Q=22`, upper-face occlusion) are documented in [docs/VISION_MODEL_TRAINING_REPORT.md](docs/VISION_MODEL_TRAINING_REPORT.md).

### B. Clinical Hybrid RAG & NLP Benchmarks (`data/eval_results/`)

| Component | Architecture / Engine | Measured Result | Notes |
| :--- | :--- | :--- | :--- |
| **Intent Classifier (Edge/CPU)** | `BiLSTM-Attention` (2-layer + Bahdanau) | **100.0% Acc · 1.00 Macro-F1** | 9 clinical intents, trained `30.18s`, `data/models/bilstm_attention.pt` |
| **Intent Classifier (Transformer)** | Fine-Tuned `DistilBERT` (top-2 + head) | **100.0% Acc · 1.00 Macro-F1** | `14.77M` trainable / `66.96M` total params (`38.65s` on MPS) |
| **Clinical NER** | Negation-Aware Hybrid Entity Extractor | **P `1.00` · R `0.9677` · F1 `0.9836`** | `CONDITION`, `MEDICATION`, `PROCEDURE`, `SYMPTOM`, `MEASUREMENT` |
| **Hybrid RAG Retrieval** | `BM25` + `MiniLM-L6-v2 FAISS` (`RRF`) | **MRR `1.00` · NDCG@k `0.8843`** | Precision@k `0.8333`, Recall@k `0.8571` over 30-case benchmark |
| **Safety Guardrails** | Emergency & Personalized Advice Filter | **87.5% (`14/16`) Compliance** | Escalates critical emergencies & blocks unsafe prescribing |

---

## 🔌 Hardware Pinout & Firmware Architecture

| Module | Interface | NodeMCU ESP8266 Pins | Role in System |
| :--- | :--- | :--- | :--- |
| **HW-227 Optical Pulse** | Analog PPG | `A0` (Signal), `3V3`, `GND` | Adaptive 100 Hz peak-to-peak heart-rate BPM detection |
| **GY-906 (MLX90614)** | Isolated Software I2C (`0x5A`) | `D2` (SDA), `D1` (SCL), `3V3`, `GND` | Non-contact peripheral skin IR surface temperature (`50 kHz` SMBus) |
| **16x2 I2C LCD (HD44780)** | Isolated Software I2C (`0x27`/`0x3F`) | `D6` (SDA), `D7` (SCL), `VU/VIN` (5V), `GND` | Flicker-free 5-screen rotating hardware vitals & status display |
| **DHT11 Sensor** | Digital 1-Wire | `D5` (GPIO 14), `3V3`, `GND` | Ambient room temperature (`C`) & relative humidity (`%`) |
| **ESP32-CAM (`OV2640`)** | Dedicated Camera Node (PSRAM) | Separate AI-Thinker `ESP32-CAM` Board | Dual-mode WebSocket `SPRV` live preview + `SCAP` high-res frame capture |

See [firmware/HARDWARE_WIRING.md](firmware/HARDWARE_WIRING.md), [firmware/HealthMonitor_ESP8266/HealthMonitor_ESP8266.ino](firmware/HealthMonitor_ESP8266/HealthMonitor_ESP8266.ino), and [firmware/ESP32_CAM_HealthVision/ESP32_CAM_HealthVision.ino](firmware/ESP32_CAM_HealthVision/ESP32_CAM_HealthVision.ino) for complete wiring and Arduino IDE settings (`Huge APP` + PSRAM enabled).

---

## 📁 Project Structure

```text
AIPoweredHealthIntelligenceSystem/
├── README.md                                      # Project specification, demos, architecture & setup
├── Dockerfile                                     # Production Azure container image (Python 3.11 + dynamic $PORT)
├── docker-compose.yml                             # Local containerized stack with persistent /app/data volume
├── render.yaml                                    # Render cloud deployment blueprint
├── requirements.txt                               # Core FastAPI, RAG, NLP & voice dependencies
├── requirements-vision.txt                        # Computer vision dependencies (Ultralytics, MediaPipe, OpenCV)
├── .env.example                                   # Safe environment variable template
│
├── pics/                                          # Curated README system demonstrations (Figures 1-12)
│
├── backend/                                       # Stateless FastAPI Production Backend
│   └── app/
│       ├── main.py                                # Lifespan initialization, WebSockets, static UI & API router
│       ├── config.py                              # Pydantic settings & isolated API credentials
│       ├── api/v1/endpoints/                      # iot, alerts, chat, voice, documents, nlp_lab, xiaozhi, health
│       ├── db/                                    # SQLite WAL engine, migrations (v1-v7), repositories, backups
│       ├── rag/                                   # Document parser, chunker, FAISS + BM25 RRF retriever, evaluator
│       ├── nlp/                                   # BiLSTM-Attention, DistilBERT, Clinical NER, attention, decoding
│       ├── services/                              # Chatbot orchestrator, alert engine, Fish Audio & Groq speech
│       └── vision/                                # Isolated Health Vision subsystem (14 modular files)
│           ├── inference.py                       # Multi-stage FER, face localization, calibration & telemetry
│           ├── explainability.py                  # Dynamic-layer Grad-CAM attribution & artifact LRU cache
│           ├── drowsiness.py                      # 6-point mathematical EAR calculation & closure streak logic
│           ├── temporal.py                        # Rolling TemporalCNNLSTM sequence buffer & ontology separation
│           ├── multi_agent.py                     # Autonomous 6-agent LangGraph wellness workflow
│           ├── esp32_cam_gateway.py               # Live WebSocket bridge for ESP32-CAM SPRV/SCAP streaming
│           ├── sensor_fusion.py                   # Timestamp-aligned CV + IoT synthesis (strict non-diagnostic)
│           └── registry.py & router.py            # Verified model manifest loader & /api/v1/vision/* API
│
├── frontend/                                      # 4-Tab Zero-Build-Step Web Workspace
│   ├── index.html                                 # Dashboard, NLP Chatbot, RAG & Health Vision SPA shell
│   ├── style.css & vision.css                     # Black/Coffee/Beige theme tokens, fixed-left split workspace
│   ├── app.js                                     # Live WebSocket vitals, alerts, streaming TTS & RAG/NLP inspector
│   ├── vision.js & onee_companion.js              # Synchronized canvas overlays, Grad-CAM slider & ONEE voice agent
│   └── test_frontend.js                           # 15 automated frontend & UI safety tests
│
├── firmware/                                      # Embedded ESP8266 & ESP32-CAM Hardware Code
│   ├── HealthMonitor_ESP8266/                     # BearSSL HTTPS telemetry + 100 Hz PPG + isolated I2C LCD
│   ├── ESP32_CAM_HealthVision/                    # PSRAM-aware OV2640 WebSocket SPRV/SCAP video node
│   ├── I2C_Bus_Scanner/                           # Diagnostic pin-pair I2C bus scanner
│   └── XiaoZhi_ESP32_Integration/                 # Optional XiaoZhi hardware MCP voice bridge
│
├── data/                                          # Corpora, evaluation outputs & verified model checkpoints
│   ├── models/                                    # BiLSTM-Attention & DistilBERT checkpoints + manifests
│   ├── vision/models/                             # YOLOv8n-cls, YOLO11n-cls, TemporalCNNLSTM, MobileNetV2, FaceLandmarker
│   └── eval_results/                              # Verified NLP & RAG evaluation JSON benchmarks
│
├── scripts/                                       # Corpus bootstrap, Kaggle vision training & gateway utilities
├── docs/                                          # Technical architecture, API, vision report & deployment guides
└── tests/                                         # 54 automated PyTest integration & unit tests
```

---

## ⚙️ Installation, Local Setup & Cloud Deployment

### Prerequisites

- **Python 3.11+** (or Docker)
- **Node.js 18+** (for running `frontend/test_frontend.js`)
- Optional API keys for LLM/Voice features: `GROQ_LLM_API_KEY`, `GROQ_STT_API_KEY`, `GROQ_TTS_API_KEY`, `FISH_API_KEY` (stored strictly in `.env`, never in frontend code)

### 1. Clone & Install Dependencies

```bash
git clone https://github.com/MohammadFayasKhan/AIPoweredHealthIntelligenceSystem.git
cd AIPoweredHealthIntelligenceSystem

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install -r requirements-vision.txt   # Optional: installs Ultralytics, MediaPipe & OpenCV for CV inference
```

### 2. Configure Environment & Bootstrap Clinical RAG Corpus

```bash
cp .env.example .env
# Populate GROQ_LLM_API_KEY, GROQ_STT_API_KEY, GROQ_TTS_API_KEY, and FISH_API_KEY inside .env

python scripts/bootstrap_corpus_and_index.py
```

### 3. Start the FastAPI Server

```bash
uvicorn backend.app.main:app --host 0.0.0.0 --port 8000 --workers 1
```

Open **[http://localhost:8000/](http://localhost:8000/)** in Google Chrome (`#overview`, `#assistant`, `#knowledge`, `#vision`), or inspect the interactive API documentation at **[http://localhost:8000/docs](http://localhost:8000/docs)**.

### 4. Production Deployment (Azure App Service / Docker / Render)

- **Azure App Service / Docker:** Build and run directly via `Dockerfile` or `docker compose up --build -d` (configured with single-worker Uvicorn, dynamic `$PORT` binding, persistent `/app/data` mount, and zero-secret `.dockerignore`).
- **Automated CI/CD:** GitHub Actions workflow under `.github/` validates tests and deploys updates straight to Azure (`Central India`). Full instructions for **Azure**, **Render**, **Railway**, **Cloud Run**, and flashing **ESP8266 / ESP32-CAM** firmware are documented in [docs/DEPLOYMENT_AND_OPERATIONS.md](docs/DEPLOYMENT_AND_OPERATIONS.md).

---

## 🧪 Testing & Verification Matrix

Both backend and frontend suites run cleanly in one command:

```bash
# Run all 54 backend integration & unit tests
.venv/bin/python -m pytest -q

# Syntax-check all frontend bundles and run all 15 frontend architecture & utility tests
node --check frontend/app.js && node --check frontend/vision.js && node --check frontend/onee_companion.js && node --test frontend/test_frontend.js
```

| Test Suite | Scope Covered | Tests | Status |
| :--- | :--- | :---: | :---: |
| `tests/test_vision_isolation_and_pipeline.py` | Vision toggle isolation (`503` when disabled), Consent/Wipe, 6-pt EAR math, `Grad-CAM`, `6-Agent` flow, multimodal tools | **12** | ✅ Passed |
| `tests/test_fish_audio_and_tts_router.py` | Fish Audio `s3-pro` TTS routing, Groq Orpheus fallback, text cleanup | **9** | ✅ Passed |
| `tests/test_agentic_streaming_and_voice.py` | Zero-delay SSE streaming, tool call orchestration, sentence splitting | **8** | ✅ Passed |
| `tests/test_iot_ingestion_and_alerts.py` | NodeMCU ESP8266 registration, median/EMA filtering, hysteresis alerts | **5** | ✅ Passed |
| `tests/test_nlp_pipeline_and_models.py` | BiLSTM-Attention & DistilBERT intent, negation NER, summarization | **4** | ✅ Passed |
| `tests/test_chatbot_guardrails_and_tools.py` | Clinical safety escalation, refusal boundaries, sensor context grounding | **4** | ✅ Passed |
| `tests/test_xiaozhi_protocol_and_mcp.py` | XiaoZhi ESP32-S3 WebSocket MCP protocol integration | **3** | ✅ Passed |
| `tests/test_groq_llm_and_speech_mocks.py` | Groq LLM & Whisper STT API mock integration | **3** | ✅ Passed |
| `tests/test_sqlite_persistence_and_backup.py` | WAL database persistence, migrations, online backup/restore | **2** | ✅ Passed |
| `tests/test_security_and_failure_recovery.py` | XSS sanitization, invalid payloads, graceful degradation | **2** | ✅ Passed |
| `tests/test_rag_ingestion_and_retrieval.py` | Document upload, chunking, BM25 + FAISS RRF retrieval, `[C1]` citations | **1** | ✅ Passed |
| `tests/test_websocket_delivery.py` | Live `/api/v1/iot/live-ws` broadcast verification | **1** | ✅ Passed |
| `frontend/test_frontend.js` | XSS safety, freshness pills, gap-aware charts, voice pacer, Health Vision & ONEE DOM contracts | **15** | ✅ Passed |
| **Total** | **Full-Stack Verification Suite** | **69** | **✅ 100% Passed** |

---

## 🔒 Privacy, Safety & Scientific Honesty

- **Opt-In Camera & Consent Controls:** Vision inference is completely disabled until the user explicitly grants consent. Disabling consent or clicking `Wipe 24h Data` clears all vision cache artifacts and database summaries immediately.
- **Zero Raw Images Saved or Sent to LLMs:** Camera frames are decoded strictly in-memory (`16 MP` decompression-bomb guard), indexed only inside a bounded `16-entry` LRU cache for interactive Grad-CAM inspection, and never persisted to SQLite or transmitted to text/voice LLMs.
- **Zero Biometric Facial Recognition:** Tracking IDs (`FACE_T1`, `FACE_T2`) are purely ephemeral session counters with no identity embedding, age inference, or biometric identification.
- **Honest Non-Diagnostic Framing:** Facial expressions (`happy`, `sad`, `neutral`, etc.) and peripheral `GY-906` IR skin surface temperatures are explicitly presented alongside caveats and calibrated confidence scores, never as medical or psychological diagnoses.
- **Core Isolation Guarantee:** Setting `VISION_ENABLED=false` disables `/api/v1/vision/*` cleanly while leaving ESP8266 vitals, Hybrid RAG, NLP Chatbot, and XiaoZhi voice endpoints untouched.

---

## 💡 Why I Built This

Most academic IoT health dashboards stop at printing raw simulated numbers on a dark chart, while standalone vision demos hallucinate emotions from whole webcam frames without real sensor context or model calibration.

I built the **AI Powered Health Intelligence System** to bridge physical hardware, explainable computer vision, grounded medical retrieval, and natural voice interaction in a transparent, production-tested engineering architecture:
- Pairs real `NodeMCU ESP8266` and `ESP32-CAM` microcontrollers directly with cloud Azure App Service deployment.
- Keeps computer vision strictly gated behind explicit opt-in consent, calibrated probabilities, dynamic `Grad-CAM`, and clean mathematical `EAR` geometry.
- Separates visual cues from physiological sensor provenance while uniting them intelligently inside a `6-Agent LangGraph` workflow and `BM25 + FAISS` clinical RAG pipeline.
- Makes health guidance feel human and accessible through **ONEE** and zero-delay streaming speech synthesis.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/MohammadFayasKhan/AIPoweredHealthIntelligenceSystem/issues).

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Added amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## ⭐ Show Your Support

If this multimodal architecture, hardware integration, or explainable CV/RAG pipeline inspired your project, give the repository a **star** → it helps a lot!

---

## 👨‍💻 Author

<div align="center">
  <h3><strong>Mohammad Fayas Khan</strong></h3>
  <p><em>B.Tech Computer Science Engineering Student → Lovely Professional University</em></p>
  <p><em>AI/ML Systems, Embedded IoT Health Telemetry & Multimodal Agents</em></p>

  <p>
    <a href="https://www.linkedin.com/in/mohammadfayaskhan/" target="_blank">
      <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
    </a>&nbsp;
    <a href="https://github.com/MohammadFayasKhan" target="_blank">
      <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
    </a>&nbsp;
    <a href="mailto:fayaskhanmohammad@gmail.com">
      <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
    </a>
  </p>
</div>

---

## 📝 License

This project is open-source and licensed under the [MIT License](LICENSE).
