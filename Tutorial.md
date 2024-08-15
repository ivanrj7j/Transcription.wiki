# Transcription API Documentation

## Endpoints

### `/transcribe`

**Description:** Transcribes an audio file and returns the transcription.

**Request:**
```bash
curl -X POST http://localhost:5000/transcribe -F "audio=@/path/to/audiofile.wav"
```

**Python Code:**
```python
import requests

url = "http://localhost:5000/transcribe"
files = {'audio': open('/path/to/audiofile.wav', 'rb')}
response = requests.post(url, files=files)
print(response.json())
```

**Example Response:**
```json
{
  "transcription": "1\n00:00:00,0 --> 00:00:03,0\n You might think I'm crazy\n\n2\n00:00:03,0 --> 00:00:05,0\n The way I've been cravin'\n\n3\n00:00:05,0 --> 00:00:07,0\n",
  "status": 200
}
```

### `/text`

**Description:** Extracts text from an uploaded audio file.

**Request:**
```bash
curl -X POST http://localhost:5000/text -F "audio=@/path/to/audiofile.wav"
```

**Python Code:**
```python
import requests

url = "http://localhost:5000/text"
files = {'audio': open('/path/to/audiofile.wav', 'rb')}
response = requests.post(url, files=files)
print(response.json())
```

**Example Response:**
```json
{
  "text": "...",
  "status": 200
}
```

### `/rawSegments`

**Description:** Extracts raw audio segments from an uploaded audio file.

**Request:**
```bash
curl -X POST http://localhost:5000/rawSegments -F "audio=@/path/to/audiofile.wav"
```

**Python Code:**
```python
import requests

url = "http://localhost:5000/rawSegments"
files = {'audio': open('/path/to/audiofile.wav', 'rb')}
response = requests.post(url, files=files)
print(response.json())
```

**Example Response:**
```json
{
  "rawSegments": [
    {
      "id": 0,
      "seek": 0,
      "start": 0.0,
      "end": 10.0,
      "text": " I'm here to see you, I'm here to see you",
      "tokens": [50364, 286, 478, 510, 281, 536, 291, 11, 286, 478, 510, 281, 536, 291, 50864],
      "temperature": 0.0,
      "avg_logprob": -0.35183995962142944,
      "compression_ratio": 1.507462686567164,
      "no_speech_prob": 0.6382015943527222
    }
  ],
  "status": 200
}
```

---

This should provide clear instructions on how to use both `curl` and the `requests` library for interacting with your API endpoints.