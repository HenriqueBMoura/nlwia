# 📝 Shorts Summary - NLWIA

> **Next Level Week IA** - An intelligent application that automatically transcribes and summarizes YouTube Shorts using AI.

## 📖 About

Shorts Summary is a web application that allows you to extract and summarize content from YouTube Shorts videos. Simply paste a YouTube Shorts URL, and the application will:

1. Download the audio from the video
2. Transcribe the audio using AI speech recognition
3. Generate a concise summary of the content

Perfect for quickly understanding the content of short videos without having to watch them!

## ✨ Features

- 🎥 **YouTube Shorts Integration** - Direct download from YouTube Shorts URLs
- 🎤 **AI Transcription** - Automatic speech-to-text using Whisper model
- 📋 **Smart Summarization** - AI-powered content summarization
- ⚡ **Fast Processing** - Optimized for videos under 60 seconds
- 🌐 **Modern Web Interface** - Clean and responsive UI
- 🇧🇷 **Portuguese Language Support** - Optimized for Portuguese audio transcription

## 🛠️ Technologies

### Frontend
- **Vite** - Next-generation frontend tooling
- **Vanilla JavaScript** - Pure JS for simplicity
- **CSS3** - Modern styling

### Backend
- **Node.js** - JavaScript runtime
- **Express** - Web framework
- **CORS** - Cross-origin resource sharing

### AI & Processing
- **@xenova/transformers** - Machine learning models (Whisper)
- **ytdl-core** - YouTube video downloader
- **ffmpeg-static** - Audio conversion
- **fluent-ffmpeg** - FFmpeg wrapper

## 📋 Prerequisites

Before running this project, make sure you have installed:

- [Node.js](https://nodejs.org/) (version 18 or higher recommended)
- npm or yarn package manager

## 🚀 Getting Started

### Installation

1. Clone the repository:
```bash
git clone https://github.com/HenriqueBMoura/nlwia.git
cd nlwia
```

2. Install dependencies:
```bash
npm install
```

### Running the Application

The application consists of two parts that need to run simultaneously:

1. **Start the backend server:**
```bash
npm run server
```
The server will start on `http://localhost:3333`

2. **Start the frontend (in a new terminal):**
```bash
npm run web
```
The web interface will open on `http://localhost:5173` (or similar)

## 💻 Usage

1. Open the web interface in your browser
2. Paste a YouTube Shorts URL in the input field
3. Click the play button to start processing
4. Wait for the audio transcription
5. View the generated summary

**Important:** Only YouTube Shorts URLs are supported, and videos must be under 60 seconds.

## 📁 Project Structure

```
nlwia/
├── public/          # Static assets (logo, etc.)
├── server/          # Backend server
│   ├── utils/       # Utility functions
│   ├── convert.js   # Audio conversion logic
│   ├── download.js  # YouTube download logic
│   ├── index.js     # Express server setup
│   ├── summarize.js # AI summarization
│   └── transcribe.js # AI transcription
├── web/             # Frontend application
│   ├── Styles/      # CSS files
│   ├── form.js      # Form handling
│   ├── main.js      # Main entry point
│   └── server.js    # API client
├── tmp/             # Temporary files (audio processing)
├── index.html       # Main HTML file
└── package.json     # Project dependencies
```

## 🔧 API Endpoints

### GET /summary/:id
Downloads, converts, and transcribes a YouTube Short.
- **Parameters:** `id` - YouTube video ID
- **Returns:** `{ result: string }` - Transcribed text

### POST /summary
Generates a summary from transcribed text.
- **Body:** `{ text: string }` - Transcribed text
- **Returns:** `{ result: string }` - Summary

## ⚠️ Limitations

- Only YouTube Shorts URLs are supported (not regular YouTube videos)
- Videos must be under 60 seconds in length
- Transcription is optimized for Portuguese language
- Processing time depends on video length and system performance

## 🤝 Contributing

Contributions are welcome! Feel free to open issues or submit pull requests.

## 📄 License

This project was created during Next Level Week IA event.

## 👨‍💻 Author

Henrique B. Moura

---

Made with ❤️ during NLW IA