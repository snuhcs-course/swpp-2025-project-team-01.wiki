# 1. Document Revision History
|Version|Date of Update|Description of Changes|
|:---:|:---:|:---:|
|v1.0.0|2025-10-05|Initial Document|
|v1.1.0|2025-10-16|Update API specifications|
|v1.2.0|2025-10-18|Update class diagram according to modification of data model architectures|
|v1.2.1|2025-10-26|Update system architecture according to modification in inference pipeline|
|v1.3.0|2025-11-02|Update Testing Plans & Class diagrams|
|v1.4.0|2025-11-15|Update class diagrams & API specs for multilingual support|
|v1.5.0|2025-11-16|Update Integration Test architecture & requirements|
|v1.5.1|2025-11-16|Update unit test coverage|
|v1.5.2|2025-11-20|Update added Integration Test Scenarios|
|v1.6.0|2025-11-20|Update API specs for TTS gender selection & backend testing details|
|v1.7.0|2025-11-28|Update backend architecture for dual ASR models, job cancellation, and worker pool details|
|v1.7.1|2025-11-28|Update backend class diagram|
|v1.7.2|2025-11-30|Update unit test coverage|
|v1.8.0|2025-12-04|Update Acceptance Testing|


# 2. System Design

## 2.1. System Architecture
We divided the system architecture of Re:View into two parts, frontend and backend.
- Frontend: We decided to use Flutter for cross-platform framework of our application Re:View.
- Backend: We decided to design our application as serverless, since the specifications of Re:View do not require databases and the app is to serve static tasks. On behalf of Google Cloud as the host, user API will be built upon FastAPI, which also binds our AI models to the application. We use PyTorch as our AI framework, which powers inference models including:
  - **Dual ASR Models (Language-optimized)**: NVIDIA Parakeet TDT 0.6B v2 (for English lectures, higher accuracy) and OpenAI Whisper Turbo (for Korean lectures, multilingual support)
  - **Slide Matching**: NVIDIA NeMo Retriever ColEmbedder (multimodal vision-text embeddings)
  - **Translation**: Tencent Hunyuan-MT-7B-fp8 (FP8 quantized bidirectional translation model for English↔Korean)
  - **TTS**: Kokoro TTS (for English lecture audio generation)

**Backend Architecture Details:**
- **Worker Pool**: 2 pipeline workers loaded sequentially to prevent CUDA initialization conflicts
- **Concurrency Control**: Global CUDA initialization lock prevents simultaneous model loading across all processors
- **Job Cancellation**: Graceful cancellation at stage boundaries (between ASR, Matching, Translation, TTS stages)
- **File Lifecycle**: Automatic cleanup of uploaded files after processing and output files after download or 30-minute timeout

<p align="center">
<img width="678" height="320" alt="System Architecture" src="https://github.com/user-attachments/assets/cbe3dc2e-47d9-41de-8ab5-3ff0cf288c37" />
</p>

## 2.2. Class Diagrams and Data Models

### 2.2.1. Frontend

<p align="center">
<img width="8635" alt="Class Diagram (Frontend)" src="https://github.com/user-attachments/assets/345ad384-67fb-4d48-ae23-9f378dd7d19a" />
</p>

### 2.2.2. Backend
<p align="center">
<img width="8363" alt="Class Diagram (Backend)" src="https://github.com/user-attachments/assets/5b190a52-35b7-4013-97e3-5c6eec24ca91" />
</p>


## 2.3. API Specifications

| Endpoint | Method | Description |
|----------|--------|-------------|
| /api/synchronize/stream | POST | Request lecture synchronization and receive real-time progress updates via Server-Sent Events (SSE) |
| /api/synchronize/status/{job_id} | GET | Query the current status of a synchronization job |
| /api/synchronize/download/{job_id} | GET | Download the generated lecture materials and TTS audio |
| /api/synchronize/cancel/{job_id} | POST | Cancel a running synchronization job |

### /api/synchronize/stream

**Request**

- **Content-Type**: `multipart/form-data`
- **Body Parameters**:
  - `audio` (file, required): Lecture audio file (mp3, wav, m4a, etc.)
  - `lecture_note` (file, required): Lecture slides PDF file
  - `lang` (string, optional): Lecture language code (`en` for English, `ko` for Korean). Default: `en`
  - `tts_gender` (string, optional): TTS voice gender for English lectures (`m` for male/am_michael, `f` for female/af_heart). Default: `f`. Note: This parameter only affects English lectures as Korean lectures do not generate TTS audio.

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

4. **`cancelled`** - Job cancelled by user
   ```json
   {
     "job_id": "550e8400-e29b-41d4-a716-446655440000",
     "status": "cancelled",
     "progress": 45.0,
     "message": "Job cancelled by user"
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
- `cancelled` - Job cancelled by user request

**Progress Range:** 0.0 to 100.0

**Note:** Progress percentages are allocated differently for English and Korean lectures to account for TTS being skipped in Korean lectures.

### /api/synchronize/status/{job_id}

**Request**

- **Path Parameter**: `job_id` (string) - Unique job identifier from the SSE stream

**Response**

```json
{
  "job_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "processing_asr",
  "progress": 45.2,
  "message": "ASR: Processing chunk 3/10...",
  "error": null,
  "created_at": "2025-10-14T10:30:00.123456",
  "completed_at": null
}
```

**Status Codes**

- `200` - Success
- `404` - Job not found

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

### /api/synchronize/cancel/{job_id}

**Request**

- **Path Parameter**: `job_id` (string) - Unique job identifier from the SSE stream

**Response**

```json
{
  "message": "Job cancellation requested",
  "job_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "processing_asr"
}
```

**Status Codes**

- `200` - Cancellation request accepted (job will be cancelled at next stage boundary)
- `404` - Job not found
- `400` - Job cannot be cancelled (already completed, failed, or cancelled)

**Important Notes**

- **Stage Boundary Cancellation**: Jobs are cancelled at stage boundaries (between ASR, Matching, Translation, TTS stages), not during GPU inference
- **Graceful Cleanup**: All uploaded files and intermediate outputs are automatically cleaned up upon cancellation
- **Cancellation Points**: The pipeline checks for cancellation:
  1. Before ASR starts
  2. After ASR completes, before Slide Matching
  3. After Slide Matching completes, before Translation
  4. After Translation completes, before TTS
  5. Before creating output ZIP
- **SSE Stream**: When cancelled, the SSE stream will send a `cancelled` event and close the connection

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

Note that the tests must be run at `frontend` directory.

**Run All Unit Tests**
```
flutter test
```
**Run Specific Test File**
```
flutter test test/features/player/player_controller_test.dart
```

**Run Tests with Coverage & Generate HTML Report**

Note that `lcov` must be installed to execute `genhtml` commands.
```
flutter test --coverage
genhtml -o coverage coverage/lcov.info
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
<img width="1217" alt="sdf" src="https://github.com/user-attachments/assets/0deed460-e220-43c7-8db2-4c799c02540a" />





## 3.1.6 Integration Testing

Integration tests verify whether different parts of the application work together correctly. They test the app as a whole, including user flows and feature interactions. As they require real devices or emulators, they are excluded from the CI process, and will be run locally.

### Architecture

#### Modular Design
- **Separation of Concerns**: Each test scenario is in its own file
- **Shared Utilities**: Common functions in `helpers/test_helpers.dart`
- **Test Orchestration**: `main_test.dart` coordinates all tests
- **Maintainability**: Easy to add, modify, or remove individual tests.

#### File Structure

```
integration_test/
├── main_test.dart                                 # Main orchestrator (132 lines)                  
├── helpers/
│   └── test_helpers.dart                          # Utilities (180+ lines)
└── scenarios/
    ├── integration_1_home_hive_subject_test.dart  # Add subject test
    ├── integration_2_home_player_test.dart        # Player navigation test
    ├── integration_3_home_tag_hive_test.dart      # Add tag test
    ├── integration_4_home_lecture_hive_test.dart  # Add lecture test
    ├── integration_5_home_settings_language_test.dart  # Language change test
    ├── integration_6_home_settings_motion_test.dart    # Reduced motion test
    ├── integration_7_home_edit_hive_test.dart     # Delete lecture test
    ├── integration_8_home_player_extended_test.dart     # Player widget test
    └── integration_9_home_filter_tag_theme_test.dart     # Edit tag theme, tag filter test
```



### Integration Test Scenarios

#### Integration 1: Home + Hive (Add Subject)
- **File**: `integration_1_home_hive_subject_test.dart`
- **Test Flow**:
  1. Opens add menu via (+) button
  2. Selects "Add subject" option
  3. Enters subject title in dialog
  4. Confirms creation
  5. Verifies subject exists in Hive via `HiveManager.getSubject()`
  6. Verifies subject appears in UI

#### Integration 2: Home + Player (Tutorial Navigation)
- **File**: `integration_2_home_player_test.dart`
- **Test Flow**:
  1. Finds tutorial lecture (`lec_demo_001`) from assets
  2. Taps on lecture to navigate to player
  3. Verifies player screen loaded
  4. Checks for transcript/subtitle visibility
  5. Toggles transcript panel if needed

#### Integration 3: Home + Tag + Hive (Add Tag)
- **File**: `integration_3_home_tag_hive_test.dart`
- **Test Flow**:
  1. Opens menu and navigates to "Manage Subjects & Tags"
  2. Switches to Tags tab
  3. Taps add tag button
  4. Enters tag name
  5. Saves tag
  6. Verifies tag exists in Hive via `HiveManager.tags`

#### Integration 4: Home + Lecture Fetch + Hive (Add Lecture)
- **File**: `integration_4_home_lecture_hive_test.dart`
- **Test Flow**:
  1. Opens add menu via (+) button
  2. Selects "Add lecture" option
  3. Simulates lecture creation (since file picker can't be mocked)
  4. Adds lecture directly via `HiveManager.addLecture()`
  5. Verifies lecture exists in Hive
  6. Verifies lecture is associated with subject

**Note**: File picker and backend API cannot be fully mocked in integration tests, so the lecture is created programmatically to simulate the backend response.

#### Integration 5: Home + Settings (Language Change)
- **File**: `integration_5_home_settings_language_test.dart`
- **Test Flow**:
  1. Opens menu and navigates to Settings
  2. Navigates to Language screen
  3. Changes language (Korean ↔ English)
  4. Verifies change via `HiveManager.settings.language`
  5. Returns to home screen
  6. Verifies UI reflects language change
  7. Restores original language

#### Integration 6: Home + Settings (Reduced Motion)
- **File**: `integration_6_home_settings_motion_test.dart`
- **Test Flow**:
  1. Navigates to Settings → Accessibility
  2. Measures transition time (motion enabled)
  3. Navigates back to Settings
  4. Returns to Accessibility
  5. Enables "Reduce Motion"
  6. Measures transition time (motion disabled)
  7. Verifies reduced motion transition is faster
  8. Restores original setting

**Performance Verification**: Uses `measureTransitionTime()` to quantify the improvement.

#### Integration 7: Home (Edit) + Hive (Delete Lecture)
- **File**: `integration_7_home_edit_hive_test.dart`
- **Test Flow**:
  1. Creates dummy lecture via `HiveManager.addLecture()`
  2. Verifies lecture exists in Hive
  3. Enables edit mode on home screen
  4. Finds and deletes the dummy lecture
  5. Confirms deletion dialog
  6. Verifies lecture removed from Hive via `HiveManager.getLecture()`
  7. Verifies lecture removed from subject


#### Integration 8: Home + Player (Double tap, language transition)
- **File**: `integration_8_home_player_extended_test.dart`
- **Test Flow**:
  1. Finds tutorial lecture (`lec_demo_001`) from assets
  2. Confirm correct navigation to appropriate player screen
  3. Double tap and confirm that the audio has skipped 10 seconds
  4. Tap on the language button on transcript panel, and confirm that language has changed


#### Integration 9: Home (Filter) + Tag Edit (color theme)
- **File**: `integration_9_home_filter_tag_theme_test.dart`
- **Test Flow**:
  1. Tap on filter pill button to see all tags and their corresponding colors
  2. Tap on one filter to see if the tag filter is effective
  3. Navigate to tag screen from home
  4. Change tag color theme
  5. Navigate back to home screen, and tap on filter pill button again to confirm that i) the color theme has changed, ii) tap on one filter and confirm that tag filter functions the same



### Running the Tests

#### Requirements
- **Flutter Version**: 3.35.4 or higher (stable channel)
- **Dart Version**: 3.9.2 or higher


**Integration tests REQUIRE a running emulator or physical device before execution.**

The tests will fail if no device is available:
```
Error: No devices found
```

#### Android Requirements

#### Android Emulator
- **Android Studio**: Arctic Fox (2020.3.1) or later
- **Android SDK**: API Level 21 (Android 5.0) or higher
- **Recommended API Level**: 33 (Android 13) or 34 (Android 14)
- **Emulator Configuration**:
  - RAM: At least 2GB (4GB recommended)
  - Internal Storage: At least 2GB
  - Hardware acceleration: Enabled (Intel HAXM or AMD-V)

#### Physical Android Device
- **Android Version**: 5.0 (API 21) or higher
- **USB Debugging**: Enabled in Developer Options
- **USB Connection**: Stable USB cable connection

### All Tests
```bash
cd frontend
flutter test integration_test/main_test.dart
```

### Individual Scenario
```bash
flutter test integration_test/main_test.dart --plain-name "Integration 1: Home + Hive (Add Subject)"

flutter test integration_test/main_test.dart --plain-name "Integration 2: Home + Player (Tutorial Navigation)"

flutter test integration_test/main_test.dart --plain-name "Integration 3: Home + Tag + Hive (Add Tag)"

flutter test integration_test/main_test.dart --plain-name "Integration 4: Home + Lecture Fetch + Hive (Add Lecture)"

flutter test integration_test/main_test.dart --plain-name "Integration 5: Home + Settings (Language Change)"

flutter test integration_test/main_test.dart --plain-name "Integration 6: Home + Settings (Reduced Motion)"

flutter test integration_test/main_test.dart --plain-name "Integration 7: Home (Edit) + Hive (Delete Lecture)"

flutter test integration_test/main_test.dart --plain-name "Integration 8: Home + Player (Double tap, language transition)"

flutter test integration_test/main_test.dart --plain-name "Integration 9: Home (Filter) + Tag Edit (color theme)"
```
Note that, individual scenario tests cannot be run on its own - it misses necessary utilities.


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
...
```

### 3.2.2 Setup Requirements

- Python 3.12
- Conda environment (swpp-backend)
- FastAPI server running on localhost:8080
- Test data files (audio and PDF)


### 3.2.3 Directory Structure
```
backend/
├── test/                          # Test files directory
│   ├── test.py                    # English lecture test (female voice, default)
│   ├── test_korean.py             # Korean lecture test
│   ├── test_male_voice.py         # English lecture test (male voice)
│   ├── test_lecture/              # Test input files
│   └── test_output/               # Test output files (auto-generated)
└── inference_models/              # AI inference pipeline package
```


### 3.2.4 Running Tests

1. Start the backend server:
```bash
cd backend
conda activate swpp-backend
python main.py
```

2. Ensure test files exist in `backend/test/test_lecture/`:
```
lecture_recording.mp3
lecture_slides.pdf
kor_lecture_recording.mp3
kor_lecture_slides.pdf
```

3. Run Tests:
```bash
cd backend

# Test 1: English lecture with female voice (default)
python test/test.py

# Test 2: Korean lecture test
python test/test_korean.py

# Test 3: English lecture with male voice
python test/test_male_voice.py

# Test 4: Job cancellation functionality
python test/test_cancellation.py
```

### 3.2.5 Testing Approach

The backend uses integration testing approach with comprehensive test scripts that validate the entire API workflow. Four test scripts cover different scenarios:

- `test.py`: Tests English lecture processing with default female TTS voice
- `test_korean.py`: Tests Korean lecture processing (no TTS generation)
- `test_male_voice.py`: Tests English lecture processing with male TTS voice
- `test_cancellation.py`: Tests job cancellation functionality with 4 comprehensive scenarios

**Standard Test Scripts** validate:
- File upload and SSE streaming
- Real-time progress updates
- Job status queries
- Result download and ZIP structure validation

**Cancellation Test Scenarios**:
1. **Early Cancellation**: Cancel job immediately after submission (before ASR starts)
2. **Mid-Processing Cancellation**: Cancel job during ASR processing (tests stage boundary cancellation)
3. **Late Cancellation**: Cancel job during slide matching (tests cleanup of partial results)
4. **Invalid Cancellation**: Attempt to cancel already completed/failed/cancelled jobs (tests error handling)

### 3.2.6 Test Coverage

We have checked all functionalities and endpoints, covering 100% of our backend code.

**Endpoints Tested:**
- GET / - Root redirect endpoint
- POST /api/synchronize/stream - Main processing endpoint with SSE
- GET /api/synchronize/status/{job_id} - Job status query
- GET /api/synchronize/download/{job_id} - Result download
- POST /api/synchronize/cancel/{job_id} - Job cancellation

**Functionality Validated:**
- Multipart file upload (audio + PDF)
- Server-Sent Events (SSE) streaming
- Progress tracking across pipeline stages
- Asynchronous processing with job IDs
- ZIP file generation and download
- Output file structure validation
- Error handling and reporting
- Job cancellation at stage boundaries
- Graceful cleanup of uploaded and intermediate files
- Language parameter handling (English vs Korean)

**Pipeline Components Tested:**
- **Dual ASR Models**: NVIDIA Parakeet TDT 0.6B v2 (English) and OpenAI Whisper Turbo (Korean)
- **Language-specific routing**: Automatic selection of appropriate ASR model based on lecture language
- Slide-audio matching/synchronization
- Bidirectional Translation (English↔Korean)
- TTS (Text-to-Speech) generation (English lectures only)
- Audio format conversion (to Opus)
- JSON timestamp generation

## 3.3 AI Pipeline Performance Assessment
We have came up with some relevant metrics and a comprehensive pipeline to measure the performance of our AI-powered synchronization. Because it is one of the most important technical points of our project, we have allocated a separate document to explain this metric. Please refer to https://github.com/snuhcs-course/swpp-2025-project-team-01/wiki/Slide-Matching-Algorithm .


## 3.4 Acceptance Testing

We will use 6 following user stories for the user acceptance test:

### 3.4.1 Lecture Generation
- User Story
  - As a student user who wants to review a lecture with only slides and audio recordings, I want to generate a synchronized lecture material from these sources, so that I can review the lecture efficiently.

- User Acceptance Criteria
  - Given: The user is on lecture generation screen.
  - When: The user select subject/language, enter week/title, upload slides/audio of the lecture, and tap the create button.
  - Then: The lecture generation goes on with the progress widget.

### 3.4.2 Synchronized seeking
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


### 3.4.3 Bilingual subtitles
- User Story
  - As a Korean user who has difficulties with English, I want to watch the lecture with Korean subtitles.

- User Acceptance Criteria
  - Given: The user is playing the lecture in a horizontal view with subtitles turned on in English.
  - When: The user taps the blue button at the top of the transcript section (ENG->KOR).
  - Then: The subtitles start to show in Korean.


### 3.4.4 Searching lectures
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

### 3.4.5 Changing between TTS/original audio
- User Story
  - As a user who thinks the transcribed sentence is a bit odd, I want to clarify it by listening to the original audio of the moment.

- User Acceptance Criteria
  - Given: The user is playing the lecture with the TTS audio.
  - When: The user taps the audio change button.
  - Then: The lecture is played with original audio of the moment.


### 3.4.6 High-contrast mode
- User Story
  - As a user with bad eyesight, I want the contents to be high-contrasted with respect to the background, so that the contents are more clearly visible.

- User Acceptance Criteria
  - Given: The user is at the accessibility features screen of settings section.
  - When: The user enables high contrast mode by tapping at the switch.
  - Then: All contents of the app (including lecture slides) becomes high-contrast.