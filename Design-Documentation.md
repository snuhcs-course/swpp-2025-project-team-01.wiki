# 1. Document Revision History
|Version|Date of Update|Description of Changes|
|:---:|:---:|:---:|
|v1.0.0|2025-XX-XX|Initial Document|

# 2. System Design

## 2.1. System Architecture
We divided the system architecture of Re:View into three parts: frontend, backend, and external storage.
- Frontend: We decided to use Flutter for the GUI framework for our Android application Re:View.
- Backend: We decided to make Google Cloud host our application. User API will be built upon FastAPI, which also binds our AI models to the application. We use PyTorch as our AI framework, which powers inference models from NVIDIA, and Kokoro TTS model.
- External Storage: As some files may be heavy in size, we picked AWS S3 for our potential external storage service.

<img width="881" height="391" alt="sys_arch drawio (1)" src="https://github.com/user-attachments/assets/2d628b1a-ac39-4ff4-9672-d8125e917fb9" />

## 2.2. Class Diagrams and Data Models

### 2.2.1. Class Diagram of the Frontend
<img width="3840" height="2652" alt="front_class_diag" src="https://github.com/user-attachments/assets/60c028f4-860c-4710-bdaa-01f753839143" />


# 3. Testing Plan
TBD