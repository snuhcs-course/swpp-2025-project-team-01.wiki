# 1. Document Revision History
|Version|Date of Update|Description of Changes|
|:---:|:---:|:---:|
|v1.0.0|2025-XX-XX|Initial Document|

# 2. System Design

## 2.1. System Architecture
We divided the system architecture of Re:View into three parts: frontend, backend, and external storage.
- Frontend: We decided to use Flutter for the GUI framework for our Android application Re:View.
- Backend: We decided to design our application as serverless, since the specifications of Re:View require databases and the app serves static tasks. On behalf of Google Cloud as the host, user API will be built upon FastAPI, which also binds our AI models to the application. We use PyTorch as our AI framework, which powers inference models from NVIDIA, and Kokoro TTS model.

<img width="521" height="391" alt="sys_arch drawio" src="https://github.com/user-attachments/assets/c910af9d-df3a-4aad-b2f3-745d3567f370" />

## 2.2. Class Diagrams and Data Models

### 2.2.1. Class Diagram of the Frontend
- Peach-colored classes inherit ChangeNotifier interface.
- Sky-colored classes inherit StatefulWidget interface.
- Red-colored classes inherit State interface.
- Aqua-colored classes are the fundamental data models.
- Grey-colored classes are the player data models.
- Pine-colored classes are to represent features dedicated to TTS audio services.

<img width="960" height="714" alt="class_diag_front" src="https://github.com/user-attachments/assets/8a968dde-0622-4c54-bfa6-9b5c7bc0bf94" />

# 3. Testing Plan
TBD