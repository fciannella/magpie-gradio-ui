# 🌍 NVIDIA Multilingual TTS Platform

A complete multilingual TTS platform with both interactive Gradio interface and REST API. Generate natural speech in 7 languages using NVIDIA's Multilingual and Magpie TTS models.

## 🚀 Quick Start

### Prerequisites
- Docker (for containerized deployment)
- MongoDB (for voice storage)
- NVIDIA NGC API Key
- OpenAI API Key (for text generation features)

### 1. Setup Environment Variables

Create a `.env` file in the project root:

```bash
# MongoDB Configuration
MONGO_INITDB_ROOT_USERNAME=admin
MONGO_INITDB_ROOT_PASSWORD=secret
MONGO_HOST=localhost
MONGO_PORT=27017
ACTOR_MONGO_HOST=localhost
ACTOR_MONGO_PORT=27017
ACTOR_MONGO_USER=admin
ACTOR_MONGO_PASS=secret
ACTOR_MONGO_DB=audio_sources_db
ACTOR_MONGO_COLLECTION=audio_prompts_a2flow

# API Keys
NGC_API_KEY=your_nvidia_ngc_api_key

# OpenAI Configuration
OPENAI_API_KEY=your_openai_api_key
OPENAI_MODEL=gpt-4o
# OPENAI_BASE_URL=https://api.openai.com/v1  # Optional: for Azure OpenAI or custom endpoints

# Interface Settings
ENABLE_GRADIO=true       # Enable Gradio Web UI
ENABLE_FASTAPI=true      # Enable FastAPI REST API
GRADIO_PORT=7861
FASTAPI_PORT=8020
```

### 2. Build Docker Image

```bash
docker build -t nvidia-tts-platform:latest .
```

### 3. Run the Container

```bash
docker run -d \
  --env-file .env \
  -p 7861:7861 \
  -p 8020:8020 \
  --name nvidia-tts-platform \
  nvidia-tts-platform:latest
```

### 4. Access the Interfaces

**Gradio Web UI:**
```
http://localhost:7861
```

**FastAPI REST API:**
```
http://localhost:8020
http://localhost:8020/docs  # Interactive API documentation
```

## 📁 Project Structure

```
nvidia-audio-gradio/
├── gradio_interface.py      # Gradio Web UI interface
├── fastapi_interface.py     # REST API interface
├── import_audio.py          # Audio import utilities
├── export_actor_data.py     # Script to export voice data
├── requirements.txt         # Python dependencies
├── Dockerfile              # Container configuration
├── start_interfaces.sh     # Startup script
├── stop_interfaces.sh      # Shutdown script
├── docs/                   # Documentation
├── utils/                  # Utility scripts
└── archived/               # Archived interfaces
```

## 🎯 Features

### Gradio Web UI
- **7 Languages Supported**: English, Spanish, French, German, Italian, Mandarin, Vietnamese
- **MultilingualTTS**: Natural-sounding speech in any supported language
- **Voice Cloning**: Upload your own voice samples or use predefined voices
- **Voice Library**: Save and manage custom voices in MongoDB
- **Text Generation**: AI-powered sample text generation in all 7 languages
- **Audio Settings**: Fine-tune temperature, CFG scale, and top-k sampling
- **Download Audio**: Built-in download button for all generated audio

### FastAPI REST API
- **Programmatic Access**: Call TTS models via HTTP REST API
- **Active Models**: Multilingual TTS (7 languages), Magpie TTS (English with emotions)
- **Batch Processing**: Generate audio for multiple texts
- **Emotion Control**: Specify emotions for voice synthesis (Magpie only)
- **Multi-Language Support**: English, Spanish, French, German, Italian, Mandarin, Vietnamese
- **Interactive Docs**: Swagger UI at `/docs` endpoint
- **Clean & Simple**: Only essential endpoints, production-ready

## 📝 Voice Management

### Import a New Voice Actor

Use `import_single_actor.py` to add a new voice with all emotions:

```bash
python import_single_actor.py
```

Edit the script configuration:
```python
AUDIO_FILE_PATH = "/path/to/your/voice.wav"
ACTOR_NAME = "Your Actor Name"
TRANSCRIPTION = "What is said in the audio"
```

See `IMPORT_INSTRUCTIONS.md` for detailed instructions.

### Export Voice Data

Extract voice data from MongoDB:

```bash
python export_actor_data.py
```

## 🛠️ Development

### Local Setup (without Docker)

```bash
# Create virtual environment
python -m venv .venv
source .venv/bin/activate  # Linux/Mac
# or
.venv\Scripts\activate     # Windows

# Install dependencies
pip install -r requirements.txt

# Run the interface
python gradio_interface.py --port 7861
```

## 🔌 Using the FastAPI

### Example API Calls

**Magpie TTS:**
```bash
curl -X POST "http://localhost:8020/magpie/synthesize" \
  -H "Content-Type: application/json" \
  -d '{
    "text": "Hello, this is a test of the Magpie TTS system.",
    "speaker_name": "Lindy",
    "emotion": "HAPPY",
    "temperature": 0.6,
    "cfg_scale": 2.5,
    "topk": 80
  }'
```

**Multilingual TTS:**
```bash
curl -X POST "http://localhost:8020/multilingual/synthesize" \
  -H "Content-Type: application/json" \
  -d '{
    "text": "Bonjour, comment allez-vous?",
    "speaker_name": "fr-FR-Female-1.0",
    "language": "fr-FR",
    "temperature": 0.8,
    "cfg_scale": 1.8,
    "topk": 80
  }'
```

**List Available Models:**
```bash
curl "http://localhost:8020/models"
```

### API Documentation

Visit `http://localhost:8020/docs` for interactive Swagger documentation with all endpoints and request/response schemas.

## 📚 Documentation

- `docs/IMPORT_INSTRUCTIONS.md` - Voice import guide
- `docs/README_whisper.md` - Whisper transcription guide
- `archived/README.md` - Information about archived interfaces
- Interactive API docs at `/docs` endpoint

## 🔧 Environment Variables Reference

| Variable | Description | Default |
|----------|-------------|---------|
| `ENABLE_GRADIO` | Enable Gradio web interface | `true` |
| `ENABLE_FASTAPI` | Enable FastAPI REST API | `true` |
| `GRADIO_PORT` | Port for Gradio interface | `7861` |
| `FASTAPI_PORT` | Port for FastAPI interface | `8020` |
| `MONGO_HOST` | MongoDB hostname | `localhost` |
| `MONGO_PORT` | MongoDB port | `27017` |
| `ACTOR_MONGO_DB` | Voice database name | `audio_sources_db` |
| `ACTOR_MONGO_COLLECTION` | Voice collection name | `audio_prompts_a2flow` |
| `NGC_API_KEY` | NVIDIA NGC API key | *required* |
| `OPENAI_API_KEY` | OpenAI API key | *required* |
| `OPENAI_MODEL` | OpenAI model to use | `gpt-4o` |
| `OPENAI_BASE_URL` | Custom OpenAI endpoint (for Azure, etc.) | *(optional)* |

## 📦 Dependencies

Core dependencies are listed in `requirements.txt`:
- **gradio** - Web interface
- **fastapi** - REST API framework
- **uvicorn** - ASGI server
- **pymongo** - Database connection
- **pydub** - Audio processing
- **librosa** - Audio analysis
- **openai** - Text generation
- **langchain-core** - LLM integration

## 🗂️ Archived Interfaces

Some interfaces (A2Flow standalone, Easy-AR-TTS, etc.) have been moved to the `archived/` directory. The FastAPI interface has been restored and is now active. See `archived/README.md` for details on other archived files.

## 📞 Support

For issues or questions, check the logs:
```bash
# Check all logs
docker logs nvidia-tts-platform

# Or check individual interface logs
tail -f logs/gradio.log
tail -f logs/fastapi.log
```

## 🔄 Deployment Sync

To sync to remote server:
```bash
rsync -avz --exclude '.git' --exclude '.gradio' --exclude '.idea' --exclude '.venv' \
  --exclude temp_files --exclude uploaded_files --exclude logs --exclude __pycache__ \
  /home/fciannella/PycharmProjects/nvidia-audio-gradio/ \
  fciannella@gemini.nvidia.com:/home/fciannella/src/nvidia-audio-gradio/
```