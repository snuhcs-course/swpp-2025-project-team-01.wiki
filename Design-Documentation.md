# 1. Document Revision History
|Version|Date of Update|Description of Changes|
|:---:|:---:|:---:|
|v1.0.0|2025-XX-XX|Initial Document|

# 2. System Design

## 2.1. System Architecture
We divided the system architecture of Re:View into three parts: frontend, backend, and external storage.
- Frontend: We decided to use Flutter for the GUI framework for our Android application Re:View.
- Backend: We decided to design our application as serverless, since the specifications of Re:View do not require databases and the app is to serve static tasks. On behalf of Google Cloud as the host, user API will be built upon FastAPI, which also binds our AI models to the application. We use PyTorch as our AI framework, which powers inference models from NVIDIA, and Kokoro TTS model.

<p align="center">
<img width="521" height="391" alt="sys_arch drawio" src="https://github.com/user-attachments/assets/c910af9d-df3a-4aad-b2f3-745d3567f370" />
</p>

## 2.2. Class Diagrams and Data Models

### 2.2.1. Class Diagram of the Frontend
- Peach-colored classes inherit ChangeNotifier interface.
- Sky-colored classes inherit StatefulWidget interface.
- Red-colored classes inherit State interface.
- Aqua-colored classes are the fundamental data models.
- Grey-colored classes are the player data models.
- Pine-colored classes are to represent features dedicated to TTS audio services.

<p align="center">
<img width="3840" alt="Re_View class diagram _ Mermaid Chart-2025-10-04-155646" src="https://github.com/user-attachments/assets/9b9f2aa0-3f26-4528-bc31-1da49d443d9f" />
</p>

### 2.2.2. Class Diagram of the Backend
<p align="center">
<img width="3840" alt="class_diag_back" src="https://github.com/user-attachments/assets/30ce9aad-8601-4f4e-b0f7-ef69f0b647e4" />
</p>

## 2.3. Implementation Details

### 2.3.1. Frontend
|Class|Method|Parameters|Return Type|Description|
|:---:|:---:|:---:|:---:|:---:|
||||||

### 2.3.2. Backend - API Specifications

| Endpoint | Method | Description |
|----------|--------|-------------|
| /synchronize | POST | Synchronize lecture materials and generate TTS audio |

**/synchronize**

**Request**

The request body should contain a list with the following elements:

- `lecture_note` (file, PDF): Lecture note document in PDF format
- `audio` (file, M4A): Recorded audio file in M4A format

**Request Example**

```
[
  {
    "lecture_note": "lecture.pdf",
    "audio": "recording.m4a"
  }
]
```

**Response**

The response includes:

- `audio_file` (file): TTS-generated audio file
- `metadata_json` (object): JSON object containing metadata and timestamps

**Response Structure**

```
{
  "metadata": {
    "total_sentences": 421,
    "total_duration": 3293.6,
    "voice": "af_heart",
    "speed": 1.0,
    "language_code": "a",
    "sample_rate": 24000
  },
  "timestamps": [
    {
      "sentence_id": 1,
      "text": " Hello, everybody.",
      "slide_number": 1,
      "start_time": 0.0,
      "end_time": 1.95,
      "duration": 1.95
    }
  ]
}
```

**Metadata Fields**
- `total_sentences` (number): Total number of sentences processed
- `total_duration` (number): Total audio duration in seconds
- `voice` (string): Voice model used for TTS
- `speed` (number): Playback speed multiplier
- `language_code` (string): Language code
- `sample_rate` (number): Audio sample rate in Hz

**Timestamp Fields**
- `sentence_id` (number): Sequential identifier assigned to each sentence
- `text` (string): Transcribed text of the sentence
- `slide_number` (number): Slide number most associated with the sentence
- `start_time` (number): Start time in seconds
- `end_time` (number): End time in seconds
- `duration` (number): Sentence duration in seconds

# 3. Testing Plan
TBD