# **Perspective Analyzer**

---

![Perspective Analyzer](assets/perspective.png)

## **✨ Functionality**

A dockerized microservices application that analyzes YouTube videos by extracting speakers' perspectives on different topics using AI-powered technologies:

- **Speaker Diarization**: Automatic speaker identification and separation using Pyannote.audio
- **Voice Transcription**: High-quality audio transcription using OpenAI Whisper
- **Relation Generation**: AI-powered graph generation showing speakers, opinions, and topics with sentiment analysis
- **Interactive Visualization**: D3.js force-directed graph with zoom, pan, and hover tooltips

## **🚀 How to Run**

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   ```

2. **Set up environment variables**
   
   Create a `.env` file in the root directory:
   ```env
   OPENAI_API_KEY=your_openai_api_key_here
   HF_TOKEN=your_huggingface_token_here
   ```
   Note your hf token should have accesss to [pyannote/speaker-diarization-3.1](https://huggingface.co/pyannote/speaker-diarization-3.1) and [pyannote/segmentation-3.0](https://huggingface.co/pyannote/segmentation-3.0)

3. **Run with Docker Compose**
   ```bash
   docker-compose up --build -d
   ```

4. **Access the application**
   
   Open your browser and navigate to: `http://localhost`

## **⚡ Powered By**

- **OpenAI Whisper** - Audio transcription
- **Pyannote.audio** - Speaker diarization
- **OpenAI GPT-3.5-turbo** - Graph generation
- **D3.js** - Interactive visualization
- **Flask** - Backend services
- **Docker** - Containerization
- **Nginx** - Frontend serving

## **⚠️ Important Notes**

1. ⚠️ **Requires GPU**: The application is configured to use NVIDIA GPU runtime for optimal performance. Ensure you have NVIDIA Container Toolkit installed.

2. ⚠️ **Video Download Reliability**: The library (PyTubeFix) that downloads video/audio from YouTube may not always be reliable due to YouTube's frequent changes.

## **👥 Team Members**

- **Ahmad Mustapha**
- **Ali Al Sahili**
- **Ayman Kanso**

## Demo
Demo **[Video](/assets/Perspective%20Analyzer.mp4)**

## **🙏 Special Thanks**

Special thanks to **[Dr. Ammar Mohanna](https://ammarmohanna.ai)** for his guidance and support.
