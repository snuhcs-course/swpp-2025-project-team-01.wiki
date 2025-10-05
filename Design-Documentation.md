# 1. Document Revision History
|Version|Date of Update|Description of Changes|
|:---:|:---:|:---:|
|v1.0.0|2025-10-05|Initial Document|

# 2. System Design

## 2.1. System Architecture
We divided the system architecture of Re:View into three parts: frontend, backend, and external storage.
- Frontend: We decided to use Flutter for cross-platform framework of our application Re:View.
- Backend: We decided to design our application as serverless, since the specifications of Re:View do not require databases and the app is to serve static tasks. On behalf of Google Cloud as the host, user API will be built upon FastAPI, which also binds our AI models to the application. We use PyTorch as our AI framework, which powers inference models from NVIDIA, and Kokoro TTS model.

<p align="center">
<img width="406" height="285" alt="System Architecture for Re:View" src="https://github.com/user-attachments/assets/4cbf81fa-bf35-4544-919a-3ea91e4d0217" />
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
<img width="3840" alt="Re_View class diagram _ Mermaid Chart-2025-10-04-155646" src="https://github.com/user-attachments/assets/9b9f2aa0-3f26-4528-bc31-1da49d443d9f" />
</p>

### 2.2.2. Backend
<p align="center">
<img width="3840" alt="class_diag_back" src="https://github.com/user-attachments/assets/30ce9aad-8601-4f4e-b0f7-ef69f0b647e4" />
</p>

## 2.3. Implementation Details

### 2.3.1. Frontend
*Note that we have omitted the descriptions and specifications for some private methods or converter methods that correspond to minor implementation details.*

**Repo Class**

| Method | Parameters | Return Type | Description |
|:---:|:---:|:---:|:---:|
| `init()` |  | `Future<void>` | Initialize the singleton class `Repo` by setting up directories, loading seed files, and preloading subjects, tags, and lectures. |
| `ensureReady()` |  | `Future<void>` | Placeholder for initialization at app startup (intended to call `init()`). |
| `getSubjects()` | `favoritesOnly`: `bool`, `filterTagIds`: `List<String>` | `List<Subject>` | Get the subjects that have all tags in `filterTagIds`; optionally limit to favorites. |
| `getTags()` |  | `List<Tag>` | Get all existing tags sorted by name (numeric > Korean > English). |
| `compareTagNames()` | `a`: `String`, `b`: `String` | `int` | Compare two tag names for sorting by type (digit, Korean, English) and lexicographical order. |
| `lecturesBySubject()` | `subjectId`: `String` | `List<Lecture>` | Get all lectures of specified `subjectId`, using cached data or placeholders. |
| `getLecture()` | `lectureId`: `String` | `Lecture?` | Get the lecture corresponding to `lectureId` from cache. |
| `preloadLectures()` | `lectureIds`: `List<String>` | `Future<void>` | Load lecture metadata for the given IDs and cache them. |
| `toggleSubjectFavorite()` | `id`: `String` | `Future<void>` | Toggle the `favorite` status of a subject and save the updated list. |
| `saveTags()` | `tags`: `List<Tag>` | `Future<void>` | Save the given list of tags to persistent storage (`tags.json`). |
| `saveTagTheme()` | `themeName`: `String` | `Future<void>` | Save the current tag color theme in local preferences. |
| `getTagTheme()` |  | `String` | Return the current tag color theme name. |
| `deleteSubject()` | `subjectId`: `String` | `Future<void>` | Delete a subject from memory and persist the change. |
| `updateSubjectLectures()` | `subjectId`: `String`, `lectureIds`: `List<String>` | `Future<void>` | Update the lecture list of a specific subject. |
| `updateSubjectTags()` | `subjectId`: `String`, `tagIds`: `List<String>` | `Future<void>` | Update the tag list associated with a specific subject. |
| `deleteLecture()` | `subjectId`: `String`, `lectureId`: `String` | `Future<void>` | Delete a lecture both from the subject’s lecture list and cached lectures. |
| `createSubject()` | `title`: `String`, `tagIds`: `List<String>` | `Future<void>` | Create a new subject with the given title and tags, assign a unique ID, and save. |
| `updateLecture()` | `lectureId`: `String`, `weekLabel`: `String?`, `title`: `String?` | `Future<void>` | Update the lecture’s metadata (e.g., title or week label) and notify listeners. |
| `refresh()` |  | `void` | Force a refresh by notifying listeners manually (useful for UI updates). |

**ThemeManager Class**

| Method | Parameters | Return Type | Description |
|:---:|:---:|:---:|:---:|
| `loadThemeMode()` |  | `Future<void>` | Load the saved theme mode from shared preferences and update the current theme accordingly. |
| `setThemeMode()` | `mode`: `String` | `Future<void>` | Change the current theme mode to the given value and save it in shared preferences. |

**AccessibilityService Class**

| Method | Parameters | Return Type | Description |
|:---:|:---:|:---:|:---:|
| `initialize()` |  | `Future<void>` | Load saved accessibility preferences (contrast, motion, captions) at app startup and mark the service as initialized. |
| `setHighContrast()` | `value`: `bool` | `Future<void>` | Change the high-contrast setting, save it to shared preferences, and notify listeners. |
| `setReduceMotion()` | `value`: `bool` | `Future<void>` | Change the reduce-motion setting, save it to shared preferences, and notify listeners. |
| `setEmphasizeCaptions()` | `value`: `bool` | `Future<void>` | Change the emphasize-captions setting, save it to shared preferences, and notify listeners. |
| `getAnimationDuration()` | `defaultDuration`: `Duration` | `Duration` | Return either the given duration or `Duration.zero` when reduce-motion mode is enabled. |
| `getAnimationCurve()` | `defaultCurve`: `Curve` | `Curve` | Return either the given curve or `Curves.linear` when reduce-motion mode is enabled. |

**LanguageService Class**

| Method | Parameters | Return Type | Description |
|:---:|:---:|:---:|:---:|
| `initialize()` |  | `Future<void>` | Load the saved language from shared preferences at app startup and set the current locale. |
| `getLanguage()` |  | `Future<String>` | *(Static)* Retrieve the saved language code from shared preferences (for backward compatibility). |
| `setLanguage()` | `language`: `String` | `Future<void>` | Save the selected language to shared preferences, update the current locale, and notify listeners. |
| `setLanguageStatic()` | `language`: `String` | `Future<void>` | *(Static)* Backward-compatible static method that delegates to `setLanguage()`. |

**PlayerScreenState Class**

| Method | Parameters | Return Type | Description |
|:---:|:---:|:---:|:---:|
| `_loadLectureData()` |  | `Future<void>` | Load all lecture-related data, including metadata (`meta.json`), transcript (`transcript.json`), and PDF slides. Initializes the PDF controller, audio playback, and sets up the initial UI state for playback. |
| `_setupAudioListeners()` |  | `void` | Set up listeners for audio playback position and state. Updates the current playback time, sentence index, and play/pause state dynamically as audio progresses. |
| `_updateCurrentSentence()` |  | `void` | Update the currently active transcript sentence based on playback position. Automatically changes the highlighted sentence, synchronizes the slide view if needed, and triggers smooth auto-scrolling when not manually scrolling. |
| `_scrollToCurrentSentence()` |  | `Future<void>` | Smoothly scroll the transcript panel to bring the current sentence into view. Uses `GlobalKey` and viewport metrics to center the sentence vertically with animation. |
| `_seekToSentence()` | `index`: `int` | `void` | Jump the audio playback to the timestamp of the sentence at the given index. Used when the user taps a transcript line. |
| `_seekToSlide()` | `slideNumber`: `int` | `void` | Seek the audio playback to the timestamp of the first transcript sentence corresponding to the given slide number. |
| `_renderPdfPage()` | `pageNumber`: `int` | `Future<Uint8List>` | Render a specific PDF page to a byte array (`Uint8List`) for use in thumbnail previews or page snapshots. *(Assumed behavior based on typical `pdfx` usage — not directly visible in the file.)* |

**AudioService Class**
| Method | Parameters | Return Type | Description |
|:---:|:---:|:---:|:---:|
| `loadAudio()` | `assetPath`: `String` | `Future<void>` | Load an audio file from the specified asset path, set its volume, and prepare the player for playback. |
| `play()` |  | `Future<void>` | Start audio playback. If the player is stopped or completed, it reloads the current asset; if paused, it resumes playback. |
| `pause()` |  | `Future<void>` | Pause the currently playing audio without resetting the playback position. |
| `seek()` | `position`: `Duration` | `Future<void>` | Seek the audio playback to the specified position. |
| `getCurrentPosition()` |  | `Future<Duration?>` | Retrieve the current playback position of the audio, or `null` if unavailable. |
| `dispose()` |  | `void` | Release player resources and close internal stream controllers for position and state updates. |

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
We will integrate all relevant test-running scripts to our CI pipeline as we finish implementing a compartment, and log the results (coverage) for each push to `main`. The testing plan covers three main components: Frontend (Flutter), Backend (FastAPI), and AI Inference Pipeline (Python).

## 3.1. Unit Tests
Since we use Flutter as our main framework, we decided to utilize the built-in `flutter_test` library for unit testing in the frontend. We'll strictly separate the testing scripts by functional compartments constituting the frontend, so that we can recognize the problematic compartment from the results of the CI pipeline.

For backend compartments, we will use `pytest`, for unit tests regarding FastAPI components.

## 3.2. Integration Tests
Again, we'll utilize the built-in `integration_test` package of Flutter for integration tests. We will also derive several behavior-driven scenarios for BDD (Behavior-Driven-Design) testing, and run the tests via `flutter_gherkin` package.

We'll make some dummy lectures, and send POST requests with `httpx` package for backend integration testing.

## 3.3. Performance Assessment
We plan to come up with some relevant metrics and setup a comprehensive pipeline to measure the performance of our AI-powered synchronization. The testing scripts will be written using `pytest` framework.