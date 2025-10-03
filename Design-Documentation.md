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

<img width="962" height="392" alt="sys_arch drawio" src="https://github.com/user-attachments/assets/6435adbf-3b1b-4d9e-a6d3-f048fcfe1877" />

## 2.2. Class Diagrams and Data Models

# 3. Testing Plan
TBD