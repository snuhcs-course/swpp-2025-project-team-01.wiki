# 1. Document Revision History
|Version|Date of Update|Description of Changes|
|:---:|:---:|:---:|
|v1.0.0|2025-10-05|Initial Document|
|v1.1.0|2025-10-16|Update API specifications|
|v1.2.0|2025-10-18|Update class diagram according to modification of data model architectures|
|v1.2.1|2025-10-26|Update system architecture according to modification in inference pipeline|

# 2. System Design

## 2.1. System Architecture
We divided the system architecture of Re:View into two parts, frontend and backend.
- Frontend: We decided to use Flutter for cross-platform framework of our application Re:View.
- Backend: We decided to design our application as serverless, since the specifications of Re:View do not require databases and the app is to serve static tasks. On behalf of Google Cloud as the host, user API will be built upon FastAPI, which also binds our AI models to the application. We use PyTorch as our AI framework, which powers inference models from NVIDIA, Hunyuan-7B, and Kokoro TTS model.

<p align="center">
<img width="498" height="352" alt="image" src="https://github.com/user-attachments/assets/1f7c5b3d-8d13-429a-8b50-6adfd89710b8" />
</p>

## 2.2. Class Diagrams and Data Models

### 2.2.1. Frontend
- Peach-colored classes inherit ChangeNotifier interface.
- Sky-colored classes inherit StatefulWidget interface.
- Red-colored classes inherit State interface.
- Aqua-colored classes are the fundamental data models.
- Grey-colored classes are the player data models.
- Pine-colored classes are to represent features dedicated to TTS audio services.

<p align="center">
<img width="5806" alt="Re_View class diagram-2025-10-18-143906" src="https://github.com/user-attachments/assets/1237b568-aa92-4850-bc8c-e196f421648b" />
</p>

### 2.2.2. Backend
<p align="center">
<img width="3840" alt="class_diag_back" src="https://github.com/user-attachments/assets/30ce9aad-8601-4f4e-b0f7-ef69f0b647e4" />
</p>

## 2.3. API Specifications

| Endpoint | Method | Description |
|----------|--------|-------------|
| /api/synchronize/stream | POST | Request lecture synchronization and receive real-time progress updates via Server-Sent Events (SSE) |
| /api/synchronize/download/{job_id} | GET | Download the generated lecture materials and TTS audio |

### /api/synchronize/stream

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

Server-Sent Events (SSE) stream with JSON data.

**Event Types:**

1. **`progress`** - Periodic progress updates
   ```json
   {
     "job_id": "550e8400-e29b-41d4-a716-446655440000",
     "status": "processing_asr",
     "progress": 25.5,
     "message": "ASR: Transcribing audio..."
   }
   ```

2. **`complete`** - Job completed successfully
   ```json
   {
     "job_id": "550e8400-e29b-41d4-a716-446655440000",
     "status": "completed",
     "progress": 100.0,
     "message": "Processing completed successfully!"
   }
   ```

3. **`error`** - Job failed
   ```json
   {
     "job_id": "550e8400-e29b-41d4-a716-446655440000",
     "status": "failed",
     "error": "Error message here",
     "message": "Processing failed: ..."
   }
   ```

**Status Values:**
- `pending` - Job created, waiting to start
- `uploading` - Files uploaded, waiting for processing
- `processing_asr` - ASR (speech-to-text) in progress (10-40%)
- `processing_matching` - Slide matching in progress (40-70%)
- `processing_tts` - TTS (text-to-speech) generation in progress (70-95%)
- `creating_output` - Creating final output ZIP file (95-100%)
- `completed` - Job completed successfully
- `failed` - Job failed with error

**Progress Range:** 0.0 to 100.0

### /api/synchronize/download/{job_id}

**Response**

The response should be a zip file that includes:

- `audio_file` (file): TTS-generated audio file (OPUS)
- `metadata_json` (object): JSON object containing metadata and timestamps

**Status Codes**

- `200` - Success (file download)
- `404` - Job not found
- `400` - Job not completed yet or failed
- `500` - Output file not found

**Important Notes**

- **One-time download**: The file is automatically deleted after successful download.
- **Retention period**: Non-downloaded files are kept for 30 minutes after completion.
- After download, the job is removed from the system.

**Metadata structure**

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
We will integrate all relevant test-running scripts to our CI pipeline as we finish implementing a compartment, and log the results (coverage) for each push to `main`. The testing plan covers three main components: Frontend (Flutter), Backend (FastAPI), and AI Inference Pipeline (Python).

## 3.1. Unit Tests
Since we use Flutter as our main framework, we decided to utilize the built-in `flutter_test` library for unit testing in the frontend. We'll strictly separate the testing scripts by functional compartments constituting the frontend, so that we can recognize the problematic compartment from the results of the CI pipeline.

For backend compartments, we will use `pytest`, for unit tests regarding FastAPI components.

## 3.2. Integration Tests
Again, we'll utilize the built-in `integration_test` package of Flutter for integration tests. We will also derive several behavior-driven scenarios for BDD (Behavior-Driven-Design) testing, and run the tests via `flutter_gherkin` package.

We'll make some dummy lectures, and send POST requests with `httpx` package for backend integration testing.

## 3.3. Performance Assessment
We plan to come up with some relevant metrics and setup a comprehensive pipeline to measure the performance of our AI-powered synchronization. The testing scripts will be written using `pytest` framework.