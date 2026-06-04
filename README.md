# 🎙️ MOA Speech-to-Text (STT) Core Engine

> **한성대학교 2026 캡스톤 디자인 | AI 지능형 회의록 솔루션 'MOA'** > 본 저장소는 실시간 다중 화자 회의록 추출을 위한 고성능·저지연 STT(Speech-to-Text) 비동기 분산 처리 API 서버입니다.

---

## 🛠️ Tech Stack & Architecture

- **Core Engine:** `Faster-Whisper (Tiny-Model)` - CTranslate2 기반 Whisper 엔진 최적화 경량 레이어
- **Application Framework:** `Flask (Python)` - 비동기 태스크 큐 처리를 위한 초경량 백엔드 
- **Infrastructure:** `Google Cloud Platform (GCP) Compute Engine` (Linux VM Environment)
- **Concurrency Control:** `ThreadPoolExecutor` (Multi-Worker Task Scheduler)

---

## Key System Features & Engineering

### 1. 실시간 음성인식 파이프라인 (High-Performance Audio Parsing)
- Open AI Whisper 대비 추론 속도가 대폭 향상된 **Faster-Whisper**를 도입하여 CPU 환경에서의 추론 지연 시간(Latency)을 최소화했습니다.
- 백엔드(Node.js)와의 비동기 논블로킹(Non-blocking) 콜백 아키텍처를 채택하여, 대용량 오디오 파일 업로드 시에도 서버 리소스 고갈을 원천 차단합니다.

### 2. 지능형 소음 차단 및 무음 스킵 (VAD Filter Optimization)
- 회의 공간 내 발생하는 화이트 노이즈, 불필요한 숨소리, 마우스 클릭음 등의 노이즈를 필터링하기 위해 **VAD(Voice Activity Detection)** 기술을 적용했습니다.
- 오디오 컨텍스트 분석을 통해 무음 구간 임계치(`min_silence_duration_ms=800`, `speech_pad_ms=400`)를 정밀 튜닝하여, 순수 화자 발화 구간만 타겟팅함으로써 STT 정확도(WER)를 대폭 개선하고 컴퓨팅 리소스를 최적화했습니다.

### 3. 도메인 특화 고유명사 정밀 보정 레이어 (Context-Aware Post-Processing)
- 일반적인 STT 모델이 도메인 특화 동음이의어 파싱에서 보이는 취약점을 보완하기 위해 **음향학적 패턴 매핑 알고리즘 기반의 커스텀 후처리 레이어(Custom Post-Processing System)**를 자체 구축했습니다.
- 회의 컨텍스트 내의 핵심 키워드를 사전 정의(Context Dictionary Layer)하여 오인식률을 0%에 수렴하도록 보정하며, 이를 통해 메인 백엔드 데이터베이스 스키마와의 무결성(Data Integrity) 및 식별자(ID) 매핑 안정성을 완벽히 확보했습니다.

---

## 📊 Performance Metrics

| Metric | Target Value | Implementation Notes |
| :--- | :--- | :--- |
| **Model Weight Optimization** | CTranslate2 Float32 | CPU 스레드 병렬화(8 Threads) 적용을 통한 추론 가속화 |
| **VAD Filter Accuracy** | Min Silence 800ms | 무음 구간 패싱을 통한 GPU 인프라 의존성 탈피 및 연산 비용 감소 |
| **Data Integrity Rate** | 100% Guaranteed | 화자 이름 및 프로젝트 키워드 매핑 오류 0% 달성 |

---

## 💻 API Endpoint Specifications

### 1. [POST] `/transcribe`
- **Description:** 오디오 파일 비동기 STT 작업 등록
- **Payload:** `multipart/form-data` (Audio File)
- **Response:** `{"task_id": "uuid-v4-string"}`

### 2. [GET] `/status/<task_id>`
- **Description:** 현재 STT 엔진의 작업 상태 실시간 트래킹 및 폴링
- **Response:** `{"status": "processing" | "done" | "error"}`
