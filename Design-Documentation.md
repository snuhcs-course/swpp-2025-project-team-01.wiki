# 1. Document Revision History
|Version|Date of Update|Description of Changes|
|:---:|:---:|:---:|
|v1.0.0|2025-10-05|Initial Document|
|v1.1.0|2025-10-16|Update API specifications|
|v1.2.0|2025-10-18|Update class diagram according to modification of data model architectures|
|v1.2.1|2025-10-26|Update system architecture according to modification in inference pipeline|
|v1.3.0|2025-11-02|Update Testing Plans & Class diagrams|
|v1.4.0|2025-11-15|Update class diagrams & API specs for multilingual support|

# 2. System Design

## 2.1. System Architecture
We divided the system architecture of Re:View into two parts, frontend and backend.
- Frontend: We decided to use Flutter for cross-platform framework of our application Re:View.
- Backend: We decided to design our application as serverless, since the specifications of Re:View do not require databases and the app is to serve static tasks. On behalf of Google Cloud as the host, user API will be built upon FastAPI, which also binds our AI models to the application. We use PyTorch as our AI framework, which powers inference models including OpenAI Whisper (for multilingual ASR supporting both English and Korean), NVIDIA NeMo Retriever ColEmbedder (for slide matching), Tencent Hunyuan-MT-7B-fp8 (FP8 quantized bidirectional translation model for English↔Korean), and Kokoro TTS (for English lecture audio generation).

<p align="center">
<img width="678" height="320" alt="System Architecture" src="https://github.com/user-attachments/assets/cbe3dc2e-47d9-41de-8ab5-3ff0cf288c37" />
</p>

## 2.2. Class Diagrams and Data Models

### 2.2.1. Frontend

<p align="center">
<img width="1200" alt="Class Diagram (Frontend)" src="https://github.com/user-attachments/assets/beb6bc1d-1bf6-4bf9-8782-d33fd4121f44" />
</p>

### 2.2.2. Backend
<p align="center">
<img width="1200" alt="Class Diagram (Backend)" src="https://github.com/user-attachments/assets/10ab6547-5595-4241-a0de-c3f6eb26e080" />
</p>


## 2.3. API Specifications

| Endpoint | Method | Description |
|----------|--------|-------------|
| /api/synchronize/stream | POST | Request lecture synchronization and receive real-time progress updates via Server-Sent Events (SSE) |
| /api/synchronize/download/{job_id} | GET | Download the generated lecture materials and TTS audio |

### /api/synchronize/stream

**Request**

- **Content-Type**: `multipart/form-data`
- **Body Parameters**:
  - `audio` (file, required): Lecture audio file (mp3, wav, m4a, etc.)
  - `lecture_note` (file, required): Lecture slides PDF file
  - `lang` (string, optional): Lecture language code (`en` for English, `ko` for Korean). Default: `en`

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
- `processing_asr` - ASR (speech-to-text) in progress
  - English lectures: 10-40%
  - Korean lectures: 10-50%
- `processing_matching` - Slide matching in progress
  - English lectures: 40-70%
  - Korean lectures: 50-80%
- `processing_translation` - Translation in progress (bidirectional: English↔Korean)
  - English lectures (en → ko): 70-80%
  - Korean lectures (ko → en): 80-95%
- `processing_tts` - TTS generation or timestamp creation
  - English lectures (TTS): 80-95%
  - Korean lectures (timestamps only): 95-99%
- `creating_output` - Creating final output ZIP file (95-100%)
- `completed` - Job completed successfully
- `failed` - Job failed with error

**Progress Range:** 0.0 to 100.0

**Note:** Progress percentages are allocated differently for English and Korean lectures to account for TTS being skipped in Korean lectures.

### /api/synchronize/download/{job_id}

**Response**

The response should be a zip file that includes:

- `audio.opus` (file): Reconstructed audio file in Opus format (English lectures only, empty for Korean lectures)
- `timestamps.json` (object): JSON object containing metadata and timestamps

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

The `timestamps.json` file contains an array of timestamp entries:

**For English Lectures:**
```json
[
  {
    "text_eng": "Welcome to this lecture on deep learning.",
    "text_kor": "딥러닝에 관한 이 강의에 오신 것을 환영합니다.",
    "slide_number": 1,
    "tts_start_time": 0,
    "tts_end_time": 3200,
    "original_start_time": 120,
    "original_end_time": 4500
  },
  {
    "text_eng": "Today we will discuss neural networks.",
    "text_kor": "오늘 우리는 신경망에 대해 논의할 것입니다.",
    "slide_number": 1,
    "tts_start_time": 3400,
    "tts_end_time": 6800,
    "original_start_time": 4600,
    "original_end_time": 8200
  }
]
```

**For Korean Lectures:**
```json
[
  {
    "text_eng": "Welcome to this lecture on deep learning.",
    "text_kor": "딥러닝에 관한 이 강의에 오신 것을 환영합니다.",
    "slide_number": 1,
    "tts_start_time": 0,
    "tts_end_time": 0,
    "original_start_time": 120,
    "original_end_time": 4500
  },
  {
    "text_eng": "Today we will discuss neural networks.",
    "text_kor": "오늘 우리는 신경망에 대해 논의할 것입니다.",
    "slide_number": 1,
    "tts_start_time": 0,
    "tts_end_time": 0,
    "original_start_time": 4600,
    "original_end_time": 8200
  }
]
```

**Timestamp Fields**
- `text_eng` (string): English text (original for English lectures, translation for Korean lectures)
- `text_kor` (string): Korean text (translation for English lectures, original for Korean lectures)
- `slide_number` (number): Corresponding slide page number (1-indexed)
- `tts_start_time` (integer): Sentence start time in reconstructed TTS audio in milliseconds (0 for Korean lectures)
- `tts_end_time` (integer): Sentence end time in reconstructed TTS audio in milliseconds (0 for Korean lectures)
- `original_start_time` (integer): Sentence start time in original lecture audio in milliseconds
- `original_end_time` (integer): Sentence end time in original lecture audio in milliseconds

**Notes:**
- For **English lectures**: `text_eng` is the original ASR output, `text_kor` is the translation
- For **Korean lectures**: `text_kor` is the original ASR output, `text_eng` is the translation
- Korean lectures do not generate TTS audio, so `tts_start_time` and `tts_end_time` are 0
- The translation processor automatically organizes results into `text_eng` and `text_kor` fields based on the source language

# 3. Testing Plan
We have integrate all relevant test-running scripts to our CI pipeline, which is run every time a member opens a pull request. The test is done automatically, and its failure would mean potential pending before the PR is merged. The testing plan covers three main components: Frontend (Flutter & Linter), Backend (FastAPI), and AI Inference Pipeline (Python).

## 3.1 Frontend

### 3.1.1 Dependencies

The following testing packages are used in this project:

```yaml
dev_dependencies:
  flutter_test:
    sdk: flutter
  integration_test:
    sdk: flutter
  mockito: ^5.4.4
  build_runner: ^2.4.13
```


### 3.1.2 Setup Requirements
```
Flutter SDK: ^3.9.2
Dart SDK: ^3.9.2
Testing Framework: flutter_test (built-in)
Mocking Framework: Mockito 5.4.4
Test Runner: Flutter test runner
```

### 3.1.3 Directory Structure
Identical to frontend/lib file directory structure, each test file in the format *_test.dart.

### 3.1.4 Running Tests

**Run All Unit Tests**
```
flutter test
```
**Run Specific Test File**
```
flutter test test/features/player/player_controller_test.dart
```

**Run Tests with Coverage**
```
flutter test --coverage
```

**Run Integration Tests**
```
flutter test integration_test/main_test.dart
```

**Run Tests on a Specific Device**
```
flutter test integration_test/main_test.dart -d <device_id>
```

**Generate Mocks**
Before running tests that use mocks, ensure mocks are generated:
```
flutter pub run build_runner build --delete-conflicting-outputs
```

## 3.1.5 Unit Tests

Unit tests verify the correctness of individual components, functions, and classes in isolation. They ensure that each unit of code performs as expected.

### Testing Results
<img width="1192" alt="Testing Results" src="https://github.com/user-attachments/assets/a4e772f7-1cfa-4954-a844-aa03739cd2c0" />


## 3.1.6 Integration Testing

Integration tests verify that different parts of the application work together correctly. They test the app as a whole, including user flows and feature interactions.

### Planned Testing Approach

Integration tests will validate complete user workflows and cross-feature interactions:

**1. User Flow Testing**
- Onboarding: Tutorial completion and initial setup
- Lecture Import: Full workflow from file selection to lecture playback
- Subject Organization: Creating subjects, assigning tags, organizing lectures
- Playback Session: Loading lecture, adjusting settings, navigating slides


**2. Feature Integration**
- Data flow between layers (UI → Controller → Service → Data)
- State persistence across screen transitions
- Settings propagation throughout the app
- Cross-feature data synchronization


**3. Platform Integration**
- File picker integration
- Audio playback with device controls
- PDF rendering and caching
- Local notifications
- Background service functionality


**4. Data Persistence Scenarios**
- App state preservation across restarts
- Settings persistence and restoration
- Lecture progress tracking
- Database migration scenarios



### Planned Test Execution Strategy

**Execution Environment:**
- Tests run on physical devices or emulators
- Requires full app initialization with all dependencies
- Uses real file system and database (not mocked)
- May include network simulation for offline scenarios

**Test Data Management:**
- Pre-seeded test data for consistent scenarios
- Test asset files (sample PDFs, audio files)
- Cleanup procedures to reset app state between tests


## 3.1.7 Static Analysis (Linter)

### Purpose
Static analysis ensures code quality, consistency, and adherence to best practices through automated linting rules. The Flutter project uses `flutter_lints` for comprehensive Dart and Flutter-specific code analysis. Every member is encouraged to run `dart format .` before making a commit, and resolve every linter warning before pushing.

### Linter Configuration

**Package:** `flutter_lints: ^5.0.0`

**Configuration File:** `analysis_options.yaml`

**Base Rule Set:** `package:flutter_lints/flutter.yaml`

### Analyzer Settings

**Excluded Files:**
- `**/*.g.dart` - Generated files (build_runner)
- `**/*.freezed.dart` - Freezed generated files
- `**/*.gr.dart` - AutoRoute generated files
- `lib/generated/**` - All generated code
- `build/**` - Build artifacts

**Strict Mode:**
```yaml
language:
  strict-casts: true        # Forbid implicit casting
  strict-raw-types: true    # Require type arguments
```

## 3.2 Backend

### 3.2.1 Dependencies
```
requests==2.32.5
sseclient-py==1.8.0
fastapi==0.118.3
sse-starlette==3.0.2
```

### 3.2.2 Setup Requirements

- Python 3.x
- FastAPI server running on localhost:8000
- Test data files (audio and PDF)


### 3.2.3 Directory Structure
```
backend/
├── test.py                        # API integration tests
└── test_lecture/                  # Test data files
    ├── lecture_recording.mp3
    └── lecture_slides.pdf
```


### 3.2.4 Running Tests

1. Start the backend server:
```
cd backend
uvicorn main:app --reload
```
2. Ensure test files exist in backend/test_lecture/:
```
lecture_recording.mp3
lecture_slides.pdf
```
3. Run Tests:
```
cd backend
python test.py
```

### 3.2.5 Testing Approach

The backend uses integration testing approach with a single comprehensive test script that validates the entire API workflow.
```
Test File: test.py
```

### 3.2.6 Test Coverage

We have checked all functionalities and endpoints reached, and covered 100% of our backend code.

**Endpoints Tested:**
- GET / - Root redirect endpoint
- POST /api/synchronize/stream - Main processing endpoint with SSE
- GET /api/synchronize/status/{job_id} - Job status query
- GET /api/synchronize/download/{job_id} - Result download

**Functionality Validated:**
- Multipart file upload (audio + PDF)
- Server-Sent Events (SSE) streaming
- Progress tracking across pipeline stages
- Asynchronous processing with job IDs
- ZIP file generation and download
- Output file structure validation
- Error handling and reporting

**Pipeline Components Tested:**
- ASR (Automatic Speech Recognition)
- Slide-audio matching/synchronization
- Translation (English to Korean)
- TTS (Text-to-Speech) generation
- Audio format conversion (to Opus)
- JSON timestamp generation

## 3.3 AI Pipeline Performance Assessment
We have came up with some relevant metrics and a comprehensive pipeline to measure the performance of our AI-powered synchronization. Because it is one of the most important technical points of our project, we have allocated a separate document to explain this metric. Please refer to https://github.com/snuhcs-course/swpp-2025-project-team-01/wiki/Slide-Matching-Algorithm .


## 3.4 Acceptance Testing

We will use 5 following user stories for the user acceptance test:

### 3.4.1 Synchronized seeking
- User Story
  - As a user who only wants to review some specific part of the lecture, I want to seek to a specific slide or a sentence, so that I can save my time trying to find where the wanted part is.

- User Acceptance Criteria (slide-wise seek)
  - Given: The slide roll is visible to the user.
  - When: The user taps at an arbitrary slide that he or she wants to seek to.
  - Then: The lecture is played synchronously from the first sentence that matched to the selected slide.

- User Acceptance Criteria (sentence-wise seek)
  - Given: The transcript is visible to the user.
  - When: The user taps at an arbitrary sentence that he or she wants to seek to.
  - Then: The lecture is played synchronously from the selected sentence.


### 3.4.2 Bilingual subtitles
- User Story
  - As a Korean user who has difficulties with English, I want to watch the lecture with Korean subtitles.

- User Acceptance Criteria
  - Given: The user is playing the lecture in a horizontal view with subtitles turned on in English.
  - When: The user taps the blue button at the top of the transcript section (ENG->KOR).
  - Then: The subtitles start to show in Korean.


### 3.4.3 Searching lectures
- User Story
  - As a user who cannot find my desired lecture, I want to get some help finding my lecture, so that I can start watching my lecture.

- User Acceptance Criteria (search by title)
  - Given: The user knows the title of the lecture.
  - When: The user taps at the search icon and types the title.
  - Then: The desired lecture appears, and is ready for playing.

- User Acceptance Criteria (search by subject)
  - Given: The user knows the subject of the lecture.
  - When: The user taps at the search icon and types the subject.
  - Then: The lectures within searched subject appears, and the user can find the desired lecture.

- User Acceptance Criteria (search by filter)
  - Given: The user knows some characteristics that are present as subject tags in the app.
  - When: The user opens the filter tab and selects relevant tags.
  - Then: Only the subjects containing all of the selected tags remain on the main screen, including the one that contains the user's desired lecture.

### 3.4.4 Changing between TTS/original audio
- User Story
  - As a user who thinks the transcribed sentence is a bit odd, I want to clarify it by listening to the original audio of the moment.

- User Acceptance Criteria
  - Given: The user is playing the lecture with the TTS audio.
  - When: The user taps the audio change button.
  - Then: The lecture is played with original audio of the moment.


### 3.4.5 High-contrast mode
- User Story
  - As a user with bad eyesight, I want the contents to be high-contrasted with respect to the background, so that the contents are more clearly visible.

- User Acceptance Criteria
  - Given: The user is at the accessibility features screen of settings section.
  - When: The user enables high contrast mode by tapping at the switch.
  - Then: All contents of the app (including lecture slides) becomes high-contrast.