<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:6A11CB,50:2575FC,100:00C9FF&height=220&section=header&text=AstraMind%20AI&fontSize=65&fontColor=ffffff&fontAlignY=40&desc=Autonomous%20Research%20Intelligence%20System&descSize=18&descAlignY=62" width="100%"/>

### Discover Knowledge. Accelerate Research.

**An AI-Powered Autonomous Research Assistant**

<br>

[![Live Demo](https://img.shields.io/badge/🚀_LIVE_DEMO-0575E6?style=for-the-badge&logo=streamlit&logoColor=white)](https://astramindaifullproject-4yxzs2ofddwsw4hgzqlape.streamlit.app/)

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://streamlit.io/)
[![Google Gemini](https://img.shields.io/badge/Google_Gemini-AI-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)](https://ai.google.dev/)
[![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge)](https://www.langchain.com/)

</div>


---
## 🚀 Live Application

Experience AstraMind AI:

**Live Demo:**

https://astramindaifullproject-4yxzs2ofddwsw4hgzqlape.streamlit.app/

---

## 📌 Project Overview

**AstraMind AI** is an AI-powered autonomous research assistant developed using Python, Google Gemini API, LangChain, and Streamlit.

The system provides an intelligent platform for knowledge discovery, document analysis, research assistance, and AI-powered question answering.

It combines Generative AI and Retrieval-Augmented Generation (RAG) to help users interact with documents, analyze images, explore academic research papers, and obtain contextual answers through a conversational interface.

AstraMind AI integrates multiple artificial intelligence capabilities into a single interactive application.

## 🎯 Project Objectives

- Develop an AI-powered research assistant.
- Simplify document-based information retrieval.
- Implement Retrieval-Augmented Generation (RAG).
- Enable intelligent document question answering.
- Provide AI-powered image analysis.
- Support voice-based interaction.
- Discover academic research papers.
- Visualize relationships between research concepts.
- Maintain local conversation history.

## ✨ Key Features

| Feature | Description |
|---|---|
| 🤖 AI Chat Assistant | Provides intelligent responses using Google Gemini. |
| 📄 Document Upload | Supports PDF, DOCX, TXT, and CSV files. |
| 🔍 RAG-Based Q&A | Retrieves relevant document information for contextual answers. |
| 🧠 Gemini Embeddings | Generates document embeddings for semantic retrieval. |
| 🖼️ Image Analysis | Analyzes uploaded images using Gemini AI. |
| 🎙️ Voice Input | Supports voice recording and audio transcription. |
| 🔊 Text-to-Speech | Converts AI responses into spoken audio. |
| 📚 Research Discovery | Searches academic papers using arXiv and Semantic Scholar. |
| 🕸️ Knowledge Graph | Visualizes concept relationships using NetworkX. |
| 💬 Chat History | Maintains local conversation history. |
| 📊 Interactive Interface | Provides an interactive Streamlit dashboard. |

## 🧠 Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Streamlit | Interactive web application |
| Google Gemini API | Generative AI and intelligent responses |
| LangChain | AI application development and retrieval |
| Gemini Embeddings | Text embedding generation |
| JSON Vector Storage | Local embedding storage |
| NetworkX | Knowledge graph visualization |
| Pandas | Data processing |
| NumPy | Numerical operations |
| arXiv API | Academic research discovery |
| Semantic Scholar API | Research paper search |
| HTML | Browser-based interface components |

## ⚙️ System Architecture

```text
             USER INPUT
                  |
                  ▼
          STREAMLIT INTERFACE
                  |
          ┌───────┴────────┐
          ▼                ▼
      TEXT INPUT       FILE UPLOAD
          |                |
          ▼                ▼
     GEMINI AI        DOCUMENT PROCESSING
          |                |
          |                ▼
          |          TEXT EXTRACTION
          |                |
          |                ▼
          |          LANGCHAIN
          |                |
          |                ▼
          |         GEMINI EMBEDDINGS
          |                |
          |                ▼
          |         JSON VECTOR STORE
          |                |
          └───────┬────────┘
                  |
                  ▼
           AI PROCESSING
                  |
          ┌───────┼────────┐
          ▼       ▼        ▼
       IMAGE    VOICE   RESEARCH
      ANALYSIS  INPUT   DISCOVERY
          |       |        |
          └───────┼────────┘
                  |
                  ▼
           AI RESPONSE
                  |
          ┌───────┴────────┐
          ▼                ▼
      CHAT OUTPUT     TEXT-TO-SPEECH
          |
          ▼
     KNOWLEDGE GRAPH
          |
          ▼
      CHAT HISTORY
```

## 🔍 Main Modules

### 1. AI Chat Assistant

- Uses Google Gemini API.
- Generates intelligent responses.
- Maintains session-based conversation context.
- Supports interactive question answering.

### 2. Document Intelligence

Supports document uploads:

- PDF
- DOCX
- TXT
- CSV

The system extracts document text and prepares it for AI-based analysis.

### 3. Retrieval-Augmented Generation (RAG)

The RAG workflow:

1. Upload a document.
2. Extract document text.
3. Split text into smaller chunks.
4. Generate embeddings using Gemini.
5. Store embeddings in a local JSON file.
6. Retrieve relevant information.
7. Generate contextual answers using Gemini.

### 4. Image Analysis

- Accepts image uploads.
- Processes images using Gemini AI.
- Generates image-related descriptions and answers.

### 5. Voice Interaction

- Supports browser-based voice recording.
- Sends audio for Gemini transcription.
- Provides AI-generated responses.
- Supports browser text-to-speech playback.

### 6. Research Discovery

Uses academic research services:

- arXiv
- Semantic Scholar

Users can search for research papers and explore academic information.

### 7. Knowledge Graph

Uses NetworkX to create a concept co-occurrence graph.

- Identifies important concepts.
- Represents relationships between concepts.
- Provides visual knowledge exploration.

### 8. Chat History

- Stores local conversation history.
- Supports reviewing previous interactions.

## 🔄 Backend Process

**Stage 1 – User Interaction**

Users enter questions, upload documents, or provide images and voice input.

**Stage 2 – Input Processing**

The application identifies the input type and processes the supplied information.

**Stage 3 – Document Processing**

Uploaded documents are extracted and converted into text.

**Stage 4 – Embedding Generation**

LangChain and Gemini embeddings process document content.

**Stage 5 – Vector Retrieval**

Relevant document information is retrieved from local JSON vector storage.

**Stage 6 – AI Processing**

Google Gemini generates contextual responses.

**Stage 7 – Research Discovery**

The application retrieves academic research information through external research APIs.

**Stage 8 – Result Visualization**

The application displays AI responses, image analysis, research results, and knowledge graphs.

## 🛠️ Project Structure

```text
AstraMind_AI_Full_Project/
│
├── app.py
├── requirements.txt
├── .env.example
├── .gitignore
│
├── assets/
│
├── data/
│   └── vector_store.json
│
├── chat_history/
│
└── README.md
```

*Note: The exact project structure may vary depending on the application version. Local JSON storage and other data files are created when required.*

## 💻 Installation & Setup

### Step 1 – Clone Repository

```bash
git clone https://github.com/saravananbass12-tech/AstraMind_AI_Full_Project.git
```

### Step 2 – Open Project Folder

```bash
cd AstraMind_AI_Full_Project
```

### Step 3 – Create Virtual Environment

```bash
python -m venv venv
```

### Step 4 – Install Required Packages

```bash
.\venv\Scripts\python.exe -m pip install -r requirements.txt
```

### Step 5 – Configure Environment Variables

Copy `.env.example` to `.env`.

Add your Gemini API key:

```env
GEMINI_API_KEY=your_actual_api_key
```

Configure the Gemini model if required:

```env
GEMINI_MODEL=your_available_gemini_model
```

### Step 6 – Run Application

```bash
.\venv\Scripts\python.exe -m streamlit run app.py
```

### Step 7 – Open Application

Open the local Streamlit URL displayed in your terminal.

## 📦 Requirements

The application uses the following Python libraries:

- streamlit
- pandas
- numpy
- langchain
- langchain-google-genai
- google-generativeai
- python-dotenv
- networkx

Install all dependencies using:

```bash
pip install -r requirements.txt
```

## 🔐 Security

- Keep Gemini API keys private.
- Never upload `.env` files to GitHub.
- Add private credentials to `.gitignore`.
- Do not expose sensitive configuration information.
- Use your own API credentials.
- Protect local document and chat data.

## ⚠️ Important Notes

- Local JSON vector storage is suitable for starter and demonstration projects.
- Large document collections may require a production vector database.
- Scanned PDFs may require OCR support.
- Voice functionality depends on browser and API support.
- Gemini model availability depends on API access.
- Semantic Scholar may apply API rate limits.
- Keep your API credentials secure.

## 🔮 Future Enhancements

- Advanced AI research recommendations.
- Multi-document intelligent analysis.
- Improved knowledge graph visualization.
- Advanced research summarization.
- More academic database integrations.
- Enhanced voice interaction.
- Improved document retrieval performance.
- Advanced research analytics.

## 🎓 Project Benefits

- Simplifies academic research.
- Reduces manual document searching.
- Provides intelligent question answering.
- Improves knowledge discovery.
- Supports multiple input formats.
- Integrates multiple AI capabilities.
- Provides an interactive research environment.

## 👨‍💻 Developer

**SARAVANAN D**

Python Developer | AI Developer | Machine Learning | Generative AI | Computer Vision | Data Analytics

**GitHub:** [saravananbass12-tech](https://github.com/saravananbass12-tech)

**LinkedIn:** [Saravanan D](https://www.linkedin.com/in/saravanan-d-226785371/)
---

<div align="center">

### 🧠 AstraMind AI

**Discover Knowledge. Accelerate Research.**

Built with ❤️ using Python and Artificial Intelligence.

**Thank You for Visiting AstraMind AI!**

</div>
