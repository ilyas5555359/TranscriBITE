# TranscriBITE

**Privacy-First AI-Powered Audio & Video Transcription Platform**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=for-the-badge&logo=ffmpeg&logoColor=white)
![AI](https://img.shields.io/badge/Artificial_Intelligence-412991?style=for-the-badge)
![Offline](https://img.shields.io/badge/Offline-First-success?style=for-the-badge)

## Overview

TranscriBITE is a privacy-focused, AI-powered platform designed to automatically convert audio and video files into text and generate intelligent summaries using locally hosted machine learning models.

Developed as part of an engineering internship project, TranscriBITE provides an alternative to cloud-based transcription services by processing media directly on the user's machine.

The platform is designed to operate offline once the required dependencies and AI models have been installed.

## Key Features

- **Automatic Speech Recognition** — Audio transcription powered by Faster-Whisper.
- **AI-Powered Summarization** — Local text summarization using Ollama.
- **Multimedia Processing** — Audio extraction from video files using FFmpeg.
- **Multilingual Support** — Automatic language detection and transcription.
- **Media Validation** — File format, size and MIME type verification.
- **Quality Analysis** — Media quality assessment before processing.
- **Progress Tracking** — Monitoring of processing stages and job status.
- **Result Export** — TXT, JSON and PDF output support.
- **Data Privacy** — Local processing without external AI API calls.
- **Modular Architecture** — Maintainable and extensible service-oriented backend.

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python, JavaScript |
| Backend Framework | FastAPI |
| Frontend | React |
| Speech Recognition | Faster-Whisper |
| AI Summarization | Ollama |
| Multimedia Processing | FFmpeg |
| Data Validation | Pydantic |
| ASGI Server | Uvicorn |
| Testing | Pytest |
| Version Control | Git & GitHub |

## System Architecture

```
flowchart TD
    A[React Frontend] --> B[FastAPI REST API]
    B --> C[Processing Service]
    C --> D[File Validation]
    D --> E[Media Quality Analysis]
    E --> F[FFmpeg Audio Processing]
    F --> G[Faster-Whisper Transcription]
    G --> H{Summary Requested?}
    H -->|Yes| I[Ollama Summarization]
    H -->|No| J[Result Generation]
    I --> J
    J --> K[TXT / JSON / PDF Export]
```

## Processing Workflow

1. Upload an audio or video file.
2. Validate the uploaded media.
3. Detect the media type and analyze its quality.
4. Extract audio if the input is a video.
5. Generate a transcription using Faster-Whisper.
6. Generate an optional AI-powered summary.
7. Prepare the results for export.
8. Download the processed output.

## Project Structure

```text
TranscriBITE/
├── backend/        # REST API and processing services
├── frontend/       # React user interface
├── docs/           # Technical documentation
├── logs/           # Application logs
├── scripts/        # Utility and automation scripts
├── storage/        # Media files and processing outputs
├── tests/          # Application tests
├── .editorconfig
├── .gitignore
├── pytest.ini
├── LICENSE
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.11
- Node.js and npm
- FFmpeg
- Ollama
- Git

### Clone the Repository

```bash
git clone https://github.com/ilyas5555359/TranscriBITE.git
cd TranscriBITE
```

### Create a Python Virtual Environment

Linux / macOS:

```bash
python3 -m venv venv
source venv/bin/activate
```

Windows:

```powershell
python -m venv venv
.\venv\Scripts\activate
```

Refer to the project documentation for dependency installation, AI model configuration and application startup instructions.

### API Documentation

Once the FastAPI backend is running, interactive API documentation is available at:

```text
http://127.0.0.1:8000/docs
```

## Privacy and Security

TranscriBITE follows a local-first approach:

- Media processing takes place on the host machine.
- Speech recognition models are executed locally.
- Summarization uses locally hosted language models.
- No external cloud transcription service is required.
- Internet connectivity is not required during inference once setup is complete.

## Use Cases

- Lecture and course transcription
- Meeting documentation
- Interview transcription
- Podcast transcription
- Educational content summarization
- Confidential audio and video processing
- Research and documentation workflows

## Testing and Quality Assurance

The project includes dedicated directories for backend and frontend testing.

The testing strategy covers:

- Media validation
- API request and response validation
- Transcription accuracy
- Error handling
- Processing performance
- System integration

## Documentation

Additional technical resources are available in the `docs/` directory:

- System architecture
- API contracts
- Processing workflows
- Project structure
- Testing documentation
- Changelog

## Development Roadmap

- Backend and frontend integration
- AI model performance optimization
- Transcription accuracy improvements
- Enhanced user experience
- Automated testing
- Cross-platform deployment
- Production-ready packaging

## Contributors

Developed collaboratively as part of an engineering internship project.

Ilyas EL HAROUGUI — AI & Backend Development

- Faster-Whisper integration
- Automatic speech recognition
- Transcription API development
- Local language model integration
- AI summarization
- Model benchmarking

Oussama ESSEDRAOUI — Full-Stack Development & Architecture

- Media processing pipeline
- File management and validation
- Frontend development
- Progress tracking
- Result export
- System architecture

## Acknowledgments

- OpenAI Whisper
- Faster-Whisper
- Ollama
- FastAPI
- FFmpeg
- React
