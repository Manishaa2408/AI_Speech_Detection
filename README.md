# AI-Generated Voice Detection

A FastAPI service that detects whether an audio sample is AI-generated or human-spoken, with support for Tamil, English, Hindi, Malayalam, and Telugu.

## How It Works

1. The client sends a Base64-encoded MP3 file with its language.
2. The API validates the request and decodes the audio.
3. OpenAI Whisper transcribes the speech and helps identify the spoken language.
4. Audio features are extracted with librosa.
5. A classifier returns the classification, confidence, human/AI probabilities, transcript, and an explanation.

## Tech Stack

- Python
- FastAPI and Uvicorn
- OpenAI Whisper
- PyTorch
- librosa
- NumPy
- Pydantic

## Setup

Create and activate a virtual environment:

```bash
python -m venv venv
```

- Windows: `venv\Scripts\Activate`
- macOS/Linux: `source venv/bin/activate`

Install dependencies:

```bash
pip install -r requirements.txt
```

Set the API key as an environment variable before starting the server:

```bash
# macOS/Linux
export VOICE_API_KEY="your-api-key"

# Windows (PowerShell)
$env:VOICE_API_KEY="your-api-key"
```

## Running the API

```bash
uvicorn app:app --reload
```

The API will be available at `http://127.0.0.1:8000`, with interactive documentation at `http://127.0.0.1:8000/docs`.

## API

### `GET /`

Health check. Returns a message confirming the API is running.

### `POST /api/voice-detection`

Headers:

- `x-api-key: <your-api-key>`
- `Content-Type: application/json`

Request body:

```json
{
  "language": "English",
  "audioFormat": "mp3",
  "audioBase64": "<base64-encoded-mp3>"
}
```

Supported languages: Tamil, English, Hindi, Malayalam, and Telugu. Only MP3 audio is accepted.

Response fields include `status`, `requestedLanguage`, `detectedLanguage`, `classification`, `confidenceScore`, `humanProbability`, `aiProbability`, `explanation`, and `transcript`.

## Project Structure

- `app.py` — FastAPI application and voice-detection endpoint
- `schemas.py` — Request and response models
- `speech/` — Whisper service, feature extraction, and classifier
- `samples/` — Sample audio files
- `test_whisper.py` — Whisper test script
