# The View Analyzer

A professional **microservices application** that analyzes YouTube political TV programs with **AI-powered transcription, speaker diarization, and intelligent graph visualization**.

## ⭐ Key Features

- � **Speaker-Labeled Transcripts**: Automatic speaker identification with formatted output
- 🤖 **Local AI Processing**: Whisper transcription + Pyannote diarization (60-75% cost savings!)
- 📊 **Interactive Visualizations**: D3.js force-directed graphs showing speakers, topics, and opinions
- � **Cost Tracking**: Real-time display of OpenAI API costs
- 📡 **Real-Time Progress**: Server-Sent Events for live processing updates
- 🎨 **Modern UI**: Purple gradient design with collapsible sections and smooth navigation
- 🐳 **Microservices**: 4 independent Docker services with health monitoring
- 💾 **Model Caching**: AI models downloaded once, cached in persistent volumes

## 🏗️ Architecture

### Microservices Stack

```
┌─────────────┐
│  Frontend   │ Nginx - Port 80 (HTML/CSS/JS/Tailwind/D3.js)
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Backend   │ Flask - Port 5000 (Orchestration + OpenAI GPT)
└──────┬──────┘
       │
       ├────────────────┬──────────────┐
       │                │              │
       ▼                ▼              ▼
┌──────────────┐ ┌──────────────┐ ┌──────────┐
│   Whisper    │ │ Diarization  │ │ OpenAI   │
│   Service    │ │   Service    │ │   API    │
│ (Port 5001)  │ │ (Port 5002)  │ │          │
└──────────────┘ └──────────────┘ └──────────┘
```

### Services

1. **Frontend Service** (Port 80)
   - Modern purple gradient UI
   - Real-time progress display
   - Cost tracking dashboard
   - Interactive D3.js graphs
   - Collapsible sections

2. **Backend Service** (Port 5000)
   - Flask orchestration layer
   - Server-Sent Events streaming
   - OpenAI GPT-3.5 integration
   - Speaker-aware graph generation

3. **Whisper Service** (Port 5001)
   - Local speech-to-text transcription
   - OpenAI Whisper base model
   - No per-request API costs
   - Models cached in Docker volume

4. **Diarization Service** (Port 5002)
   - Pyannote.audio 3.1 pipeline
   - Automatic speaker identification
   - Speaker timestamps and segments
   - Models cached in Docker volume

## 📝 Speaker-Labeled Output

Traditional transcription:
```
Welcome to the show. I believe healthcare reform is important but my opponent disagrees.
```

**The View Analyzer output:**
```
SPEAKER_00: Welcome to the show.

SPEAKER_01: I believe healthcare reform is important.

SPEAKER_02: I disagree with that approach. Let me explain why.
```

## 🚀 Quick Start

### Prerequisites

- Docker Desktop installed and running
- OpenAI API key ([Get one](https://platform.openai.com/api-keys))
- HuggingFace token ([Get one](https://huggingface.co/settings/tokens))
  - Accept license: https://huggingface.co/pyannote/speaker-diarization-3.1

### 5-Minute Setup

1. **Navigate to project:**
   ```powershell
   cd C:\Users\user\Desktop\hackation
   ```

2. **Configure environment:**
   ```powershell
   copy .env.example .env
   # Edit .env and add:
   # OPENAI_API_KEY=sk-your-key-here
   # HUGGINGFACE_TOKEN=hf_your-token-here
   ```

3. **Build and launch:**
   ```powershell
   docker-compose up --build -d
   ```

4. **First run - Model download** (one-time, ~5-10 minutes):
   - Whisper base model: ~140MB
   - Diarization model: ~1.5GB
   - Models cached in volumes for instant subsequent runs!

5. **Access application:**
   ```
   Open: http://localhost
   ```

## 💰 Cost Comparison

### Before (OpenAI Whisper API):
- Transcription: $0.006/minute
- Graph Generation: ~$0.002-0.010
- **Total per video: $0.008-0.016**

### After (Local Whisper + Diarization):
- Transcription: **FREE** (local)
- Speaker Diarization: **FREE** (local)
- Graph Generation: ~$0.002-0.010
- **Total per video: $0.002-0.010**

**Savings: 60-75% cost reduction!** 💰

## 📊 Processing Flow

```
1. User pastes YouTube URL
   ↓
2. Backend downloads audio (PyTube)
   ↓
3. Diarization Service identifies speakers & timestamps
   ↓
4. Whisper Service transcribes speech to text
   ↓
5. Backend merges transcript with speaker labels
   ↓
6. OpenAI GPT generates graph with speaker context
   ↓
7. Frontend displays interactive D3.js visualization
   ↓
8. User explores graph, views costs, reads transcript
```

## 🎯 Use Cases

Perfect for analyzing:
- Political debates
- News interviews
- Panel discussions
- Congressional hearings
- Town halls
- Press conferences

## 📈 Performance

### 10-Minute Political Debate Video:

| Task | Time | Cost |
|------|------|------|
| Download audio | 10-30 sec | Free |
| Speaker diarization | 30-60 sec | Free |
| Whisper transcription | 1-2 min | Free |
| Merge & format | 1-2 sec | Free |
| GPT graph generation | 5-10 sec | ~$0.005 |
| **Total** | **2-4 min** | **~$0.005** |

## 🛠️ Tech Stack

### Frontend:
- HTML5, CSS3, JavaScript ES6
- Tailwind CSS (CDN)
- D3.js v7 (force-directed graphs)
- Nginx alpine

### Backend:
- Python 3.11
- Flask 2.3.3 + Flask-CORS
- PyTubefix (YouTube download)
- OpenAI API (GPT-3.5-turbo)
- Requests library

### AI Services:
- OpenAI Whisper (base model)
- Pyannote.audio 3.1 (speaker diarization)

### Infrastructure:
- Docker & Docker Compose
- Persistent volumes for model caching
- Service health checks
- Auto-restart on failure

## 📚 Documentation

- **QUICKSTART_MICROSERVICES.md** - Fast setup guide
- **MICROSERVICES_UPDATE.md** - Architecture details
- **SPEAKER_LABELED_UPDATE.md** - Transcription system
- **SETUP_COMPLETE.md** - Complete reference
- **INSTALLATION.md** - Detailed setup
- **PROJECT_STRUCTURE.md** - Code organization

## 🔧 Configuration

### Whisper Model Size:

Edit `docker-compose.yml`:
```yaml
whisper-service:
  environment:
    - WHISPER_MODEL=base  # Options: tiny, base, small, medium, large
```

| Model | Size | Speed | Accuracy |
|-------|------|-------|----------|
| tiny | 75MB | Fastest | Good |
| base | 140MB | Fast | **Better** ← Default |
| small | 460MB | Medium | Great |
| medium | 1.5GB | Slow | Excellent |
| large | 2.9GB | Slowest | Best |

## 🐛 Troubleshooting

### Services won't start:
```powershell
docker-compose logs
docker-compose ps
```

### Diarization fails:
- Check HuggingFace token in `.env`
- Verify you accepted model license
- View logs: `docker-compose logs diarization-service`

### Out of memory:
- Use smaller Whisper model (tiny or base)
- Close other applications
- Allocate more RAM to Docker

### Port conflicts:
```powershell
# Check ports
netstat -ano | findstr :80
netstat -ano | findstr :5000

# Change ports in docker-compose.yml if needed
```

## 🧪 Testing

### Health Checks:
```powershell
curl http://localhost:5001/health  # Whisper
curl http://localhost:5002/health  # Diarization  
curl http://localhost:5000/        # Backend
```

### Test Transcription:
```powershell
cd backend
python transcription.py -u "https://www.youtube.com/watch?v=VIDEO_ID" -v
```

## 🚀 Deployment

### Stop Services:
```powershell
docker-compose down
```

### Restart Services:
```powershell
docker-compose restart
```

### Rebuild After Changes:
```powershell
docker-compose up --build -d
```

### Clean Slate (removes volumes):
```powershell
docker-compose down -v
```

## 🎁 Features in Detail

### Real-Time Progress Updates:
- Downloading audio...
- Identifying speakers...
- Transcribing with Whisper...
- Merging speaker labels...
- Generating graph...

### Cost Tracking:
- Transcription cost: $0.00 (local!)
- Analysis cost: ~$0.005
- Total cost displayed live

### Interactive Graph:
- Drag nodes to explore
- Color-coded sentiments (green/yellow/red)
- Speaker, topic, and opinion nodes
- Labeled relationships
- Reset view button

### Collapsible Sections:
- Show/hide progress updates
- Smooth scroll navigation
- Mobile-responsive design

## 🤝 Contributing

This is a complete, production-ready application. Feel free to:
- Fork and customize
- Report issues
- Suggest enhancements
- Share your use cases

## 📄 License

Open source - use freely for your projects!

## 🙏 Acknowledgments

- OpenAI (Whisper & GPT)
- Pyannote.audio team
- D3.js community
- Tailwind CSS

---

## 🎯 Quick Commands

```powershell
# Start

## Usage

1. Open your browser and go to `http://localhost`
2. Paste a YouTube URL of a political TV program
3. Click "Analyze" button
4. Watch the real-time progress updates:
   - Attempting to fetch existing transcript
   - If that fails, downloading video audio (lowest quality)
   - Transcribing with Whisper AI
   - Analyzing and generating graph
5. Explore the interactive graph:
   - **Blue nodes**: Speakers
   - **Purple nodes**: Topics/Nouns
   - **Green nodes**: Positive opinions
   - **Gray nodes**: Neutral opinions
   - **Red nodes**: Negative opinions
   - Drag nodes to rearrange the graph
   - Hover over nodes to see details

## How It Works

### Transcript Extraction (with Fallback)
1. **First attempt**: Uses YouTube Transcript API to fetch existing captions
2. **Second attempt**: Tries alternative transcript sources/languages
3. **Fallback**: If no transcripts available:
   - Downloads audio from video (lowest quality, audio-only stream)
   - Uses OpenAI Whisper (base model) to transcribe audio
   - All progress shown in real-time on the frontend

### Analysis Pipeline
1. Transcript is sent to OpenAI GPT-3.5
2. AI extracts speakers, topics, and opinions
3. Sentiment analysis classifies opinions (positive/neutral/negative)
4. Graph structure is generated compatible with D3.js
5. Frontend renders interactive force-directed graph

## Project Structure

```
hackation/
├── frontend/
│   ├── index.html          # Main HTML page
│   ├── app.js             # Frontend JavaScript logic
│   ├── Dockerfile         # Frontend Docker configuration
│   └── nginx.conf         # Nginx server configuration
├── backend/
│   ├── app.py             # Flask application entry point
│   ├── transcript_fetcher.py  # YouTube transcript extraction
│   ├── graph_generator.py     # OpenAI-powered graph generation
│   ├── requirements.txt       # Python dependencies
│   └── Dockerfile            # Backend Docker configuration
├── docker-compose.yml     # Docker Compose configuration
├── .env.example          # Environment variables template
└── README.md            # This file
```

## API Endpoints

### POST /analyze-stream
Analyzes a YouTube video with real-time progress updates via Server-Sent Events (SSE).

**Request:**
```json
{
  "youtube_url": "https://www.youtube.com/watch?v=VIDEO_ID"
}
```

**Response (Stream):**
```
data: {"type": "progress", "message": "Attempting to fetch existing transcript..."}
data: {"type": "progress", "message": "Downloading audio from YouTube..."}
data: {"type": "progress", "message": "Transcribing with Whisper..."}
data: {"type": "complete", "graph": {...}}
```

### POST /analyze
Legacy endpoint - analyzes without progress updates.

**Request:**
```json
{
  "youtube_url": "https://www.youtube.com/watch?v=VIDEO_ID"
}
```

**Response:**
```json
{
  "graph": {
    "nodes": [
      {
        "id": "speaker1",
        "label": "Speaker Name",
        "type": "speaker"
      },
      {
        "id": "topic1",
        "label": "Topic Name",
        "type": "topic"
      },
      {
        "id": "opinion1",
        "label": "Opinion text",
        "type": "opinion",
        "sentiment": "positive"
      }
    ],
    "links": [
      {
        "source": "speaker1",
        "target": "topic1",
        "label": "discusses"
      }
    ]
  }
}
```

### GET /health
Health check endpoint.

## Development

### Run backend locally (without Docker):
```bash
cd backend
pip install -r requirements.txt
set OPENAI_API_KEY=your_key_here
python app.py
```

### Run frontend locally:
Simply open `frontend/index.html` in a browser, or use a local server:
```bash
cd frontend
python -m http.server 8000
```

## Troubleshooting

1. **No transcript available**: The app will automatically fall back to downloading and transcribing the video with Whisper. This takes longer but works for any video.

2. **Whisper transcription is slow**: The base Whisper model is used for balance between speed and accuracy. For longer videos, this can take several minutes. Progress is shown in real-time.

3. **OpenAI API errors**: Check that your API key is valid and you have credits available.

4. **Docker issues**: Make sure Docker is running and ports 80 and 5000 are available.

5. **CORS errors**: The backend has CORS enabled. If you still see errors, check that both containers are running.

6. **Out of memory**: Whisper requires significant RAM. If you encounter memory issues, you can:
   - Close other applications
   - Increase Docker's memory allocation
   - Try shorter videos first

### Test Transcript Fetcher Standalone

You can test the transcript fetcher independently:
```bash
cd backend
python transcript_fetcher.py --url "https://www.youtube.com/watch?v=VIDEO_ID" --verbose
```

Or with output to file:
```bash
python transcript_fetcher.py -u "VIDEO_URL" -o transcript.txt -v
```

## License

MIT License - Feel free to use and modify as needed.

---

## 🎯 Quick Commands

```powershell
# Start
docker-compose up -d

# Stop
docker-compose down

# Logs
docker-compose logs -f

# Rebuild
docker-compose up --build -d

# Health check
docker-compose ps

# Test services
curl http://localhost:5001/health  # Whisper
curl http://localhost:5002/health  # Diarization
```

**Open http://localhost and start analyzing political videos!** 🎬📊🤖

---

**The View Analyzer** - Professional AI-powered political video analysis with speaker identification and intelligent visualization.

