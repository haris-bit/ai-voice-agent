# AI Voice Agent

A voice agent application using Whisper for speech recognition.

## Setup Instructions

### 1. Download Whisper Models

The Whisper models are too large to be stored in this repository. You need to download them separately:

1. Download the Whisper binary files from the [official whisper.cpp releases](https://github.com/ggerganov/whisper.cpp/releases)
2. Extract the files to the `whisper-bin-x64/` directory
3. Download the model files:
   - `ggml-base.en.bin` (141MB) - English base model
   - Place it in `whisper-bin-x64/Release/models/`

### 2. Install Dependencies

```bash
npm install
```

### 3. Run the Application

```bash
node sample.js
```

## Project Structure

- `whisper-bin-x64/` - Whisper binary files and models (not tracked in Git)
- `whisper.cpp/` - Whisper C++ source code
- `sample.js` - Main application file
- `package.json` - Node.js dependencies

## Notes

- The `whisper-bin-x64/` directory is excluded from Git due to file size limitations
- Model files need to be downloaded separately as they exceed GitHub's 100MB limit
- This project uses the whisper.cpp implementation for efficient speech recognition
