# NeoASK — AI-Powered Video Intelligence & RAG Assistant

NeoASK is an end-to-end Generative AI application that transforms video and audio content into searchable knowledge using speech recognition, large language models, semantic embeddings, and Retrieval-Augmented Generation (RAG).

The application enables users to process YouTube videos or local media files, generate transcripts, extract meaningful insights, and interact with their content through a context-aware AI assistant.

## Key Features

- **Video and Audio Processing:** Process YouTube URLs and locally uploaded video or audio files.
- **Dual Transcription Engine:** OpenAI Whisper for English and Sarvam AI for Hinglish speech-to-English transcription.
- **AI-Powered Summarization:** Generate concise summaries using a map-reduce summarization pipeline.
- **Automatic Title Generation:** Generate relevant titles from transcripts.
- **Intelligent Insight Extraction:** Identify action items, key decisions, and unresolved questions.
- **Retrieval-Augmented Generation:** Ask natural language questions based on processed transcripts.
- **Semantic Search:** Retrieve relevant transcript chunks using vector embeddings and similarity search.
- **Video-Specific Retrieval:** Maintain separate vector collections for videos processed through the web application.
- **Interactive Dashboard:** Access processed videos, summaries, transcripts, insights, and AI chat.
- **Export Functionality:** Copy transcripts and summaries or download summaries.
- **Responsive Interface:** Support light and dark themes.

## Technology Stack

| Component              | Technology                          |
| ---------------------- | ----------------------------------- |
| Programming Language   | Python                              |
| Large Language Model   | Google Gemini 2.5 Flash             |
| AI Orchestration       | LangChain, LCEL                     |
| English Transcription  | OpenAI Whisper                      |
| Hinglish Transcription | Sarvam AI                           |
| Embedding Model        | all-MiniLM-L6-v2                    |
| Embedding Framework    | Hugging Face, Sentence Transformers |
| Vector Database        | ChromaDB                            |
| Deep Learning          | PyTorch                             |
| Backend                | FastAPI, Uvicorn                    |
| Media Processing       | yt-dlp, Pydub, FFmpeg               |
| Frontend               | HTML5, CSS3, JavaScript             |
| Configuration          | Python-dotenv                       |

## End-to-End Workflow

1. The user provides a YouTube URL or uploads a local media file.
2. Audio is extracted, converted when necessary, and divided into manageable chunks.
3. The selected transcription engine converts speech into text.
4. Gemini generates a title, summary, action items, key decisions, and open questions.
5. The transcript is divided into overlapping text chunks.
6. Hugging Face generates semantic embeddings.
7. ChromaDB stores the transcript embeddings.
8. User questions trigger similarity-based retrieval.
9. Retrieved context and the user question are passed to Gemini.
10. The generated answer is displayed in the chat interface.

## RAG Implementation

NeoASK implements a custom Retrieval-Augmented Generation pipeline using LangChain Expression Language (LCEL).

### Configuration

| Parameter                      | Value                          |
| ------------------------------ | ------------------------------ |
| Text Splitter                  | RecursiveCharacterTextSplitter |
| RAG Chunk Size                 | 500 characters                 |
| RAG Chunk Overlap              | 50 characters                  |
| Summarization Chunk Size       | 3,000 characters               |
| Summarization Chunk Overlap    | 200 characters                 |
| Embedding Model                | all-MiniLM-L6-v2               |
| Embedding Device               | CPU                            |
| Retrieval Method               | Similarity Search              |
| Top-K Retrieval                | 4                              |
| Vector Storage                 | ChromaDB                       |
| Default LLM                    | Gemini 2.5 Flash               |
| RAG Temperature                | 0.3                            |
| Summarization Temperature      | 0.3                            |
| Insight Extraction Temperature | 0.2                            |

### Context-Grounded Question Answering

The retrieval pipeline identifies relevant transcript chunks and passes them to the language model alongside the user's question.

The model is instructed to answer only using the retrieved transcript context. When relevant information is unavailable, it is instructed to respond with:

> I could not find this information in the meeting transcript.

This approach is designed to reduce hallucinations and improve answer relevance.

## Project Structure

```
NeoASK/
├── core/
│   ├── extractor.py
│   ├── rag_engine.py
│   ├── summarizer.py
│   ├── transcriber.py
│   └── vector_store.py
├── frontend/
│   ├── css/
│   │   ├── chat.css
│   │   ├── dashboard.css
│   │   ├── results.css
│   │   └── style.css
│   ├── js/
│   │   ├── api.js
│   │   ├── chat.js
│   │   ├── dashboard.js
│   │   ├── main.js
│   │   ├── results.js
│   │   └── theme.js
│   ├── pages/
│   │   ├── chat.html
│   │   ├── dashboard.html
│   │   └── results.html
│   └── index.html
├── utils/
│   └── audio_processor.py
├── .env.example
├── .gitignore
├── api.py
├── main.py
├── Requirements.txt
├── test.py
└── README.md
```

## Installation and Setup

### Prerequisites

- Python 3.14 (development environment: Python 3.14.10)
- Git
- FFmpeg installed and available in the system PATH
- Google Gemini API key
- Sarvam AI API key for Hinglish transcription
- Internet connectivity for API requests and model downloads

### 1. Clone the Repository

Clone this repository using the URL available under the GitHub Code button and navigate into the project directory.

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate on Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

Activate on Linux or macOS:

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
python -m pip install -r Requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file using the provided `.env.example` template.

Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Linux or macOS:

```bash
cp .env.example .env
```

Configure the following variables:

```env
GOOGLE_API_KEY=your_google_api_key_here
GEMINI_MODEL=gemini-2.5-flash

SARVAM_API_KEY=your_sarvam_api_key_here
SARVAM_STT_MODEL=saaras:v2.5

WHISPER_MODEL=small
```

API keys must be kept private and should never be committed to version control.

### 5. Verify FFmpeg

```bash
ffmpeg -version
```

### 6. Start the Application

```bash
python -m uvicorn api:app --reload
```

Open the application in your browser:

```
http://127.0.0.1:8000
```

Interactive API documentation:

```
http://127.0.0.1:8000/docs
```

### Command-Line Mode

NeoASK also supports direct interaction through the terminal.

```bash
python main.py
```

## API Endpoints

| Method | Endpoint                            | Description                         |
| ------ | ----------------------------------- | ----------------------------------- |
| GET    | `/api/health`                       | Application health check            |
| POST   | `/api/process-video`                | Process a YouTube URL or media file |
| GET    | `/api/videos`                       | List processed videos               |
| GET    | `/api/videos/{video_id}`            | Retrieve video details              |
| GET    | `/api/videos/{video_id}/summary`    | Retrieve generated summary          |
| GET    | `/api/videos/{video_id}/transcript` | Retrieve transcript                 |
| POST   | `/api/videos/{video_id}/chat`       | Ask transcript-based questions      |

## Supported Media Formats

- MP4
- MP3
- WAV
- M4A
- MOV
- WEBM
- AAC
- FLAC

Maximum file upload size: 500 MB.

## Application Demo

https://github.com/user-attachments/assets/a06d28b8-2a9e-4e35-9f9e-ddffca9ea0d7

## Use Cases

- Meeting summarization and analysis
- Lecture and educational content exploration
- Webinar knowledge extraction
- Podcast analysis
- Interview summarization
- Action item and decision tracking
- Question answering over video and audio content

## Engineering Highlights

- Modular Python backend with separation of processing, transcription, generation, and retrieval.
- Language-based transcription engine selection.
- Chunk-based audio processing and map-reduce summarization.
- Custom LCEL-based RAG pipeline.
- Persistent local vector storage.
- Video-specific vector collections for web-based processing.
- REST API integration with an interactive frontend.
- Environment-based configuration and secret management.

## Testing and Validation

- Local application workflow tested during development.
- Installed dependency consistency verified using `pip check`.
- Dependency resolution verified using pip's dry-run mode.
- Manual transcription, summarization, and insight extraction script available in `test.py`.

## Current Limitations

- The application is currently designed for local execution.
- Video metadata and active RAG chains are stored in memory and are not restored automatically after a server restart.
- Processing time depends on media duration, hardware, and external API response times.
- Chat questions are processed independently without conversational memory in the RAG pipeline.
- External AI services may have usage limits and associated costs.
- Authentication and multi-user access control are not implemented.

## Future Enhancements

- [ ] Docker containerization
- [ ] AWS cloud deployment
- [ ] Publicly accessible live application
- [ ] RAG evaluation and performance benchmarking
- [ ] User authentication and authorization
- [ ] Automated testing and CI/CD

## Project Status

The core application is implemented and runs locally. Future development will focus on cloud deployment, scalability, retrieval evaluation, and production readiness.
