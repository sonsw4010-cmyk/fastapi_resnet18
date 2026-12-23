# FastAPI ResNet-18 동기·비동기 AI 서빙 및 성능 벤치마크

[![CI](https://github.com/sonsw4010-cmyk/fastapi_resnet18/actions/workflows/ci.yml/badge.svg)](https://github.com/sonsw4010-cmyk/fastapi_resnet18/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-ResNet--18-EE4C2C?logo=pytorch&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?logo=celery&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker%20Compose-2496ED?logo=docker&logoColor=white)

> 콩잎 질병 3클래스(`angular_leaf_spot`, `bean_rust`, `healthy`) 분류 모델(`microsoft/resnet-18`)을 파인튜닝하고, **FastAPI 동기 API**와 **Celery · Redis · PostgreSQL 비동기 워커 파이프라인**으로 이중 서빙하여 응답 지연 및 캐시 효율을 실측 비교한 프로젝트입니다.

---

## 1. 핵심 벤치마크 성과

| 지표 | 측정 결과 | 비고 |
| :--- | :--- | :--- |
| **HTTP 응답 시간 단축** | **210 ms → 40 ms (-80.95%)** | Sync MISS vs Async 접수(HTTP 202), 5회 반복 중앙값 |
| **Redis Cache HIT 응답** | **18 ms** (`inference_ms=NULL`) | 동일 이미지 재요청 시 모델 연산 생략 |
| **RTX 3060 GPU 순수 추론** | **22.15 ms** (Worker **18.71 ms**) | CUDA 가속 실측 (동기 HTTP 전체 38.5 ms) |
| **모델 검증 정확도** | **76.69%** (Best Epoch 2) | `microsoft/resnet-18` Head-only Fine-tuning (Train 1,034 / Val 133) |
| **기술 문서화 & 검증** | **보고서 8종 + `pytest` 자동화** | 아키텍처·API·DB·성능·오류 분석 및 실행 증빙 완비 |

### 동기 vs 비동기 & 캐시 비교 (MISS 5회 중앙값 · HIT 1회 실측)

| 경로 | 캐시 | 측정 횟수 | HTTP 응답 (ms) | 순수 추론 (ms) | 전체 확인 시간 (ms) | 해석 |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Sync** (`/vision/sync/`) | MISS | 5회 중앙값 | 210 | 87.0 | 210 | 요청 스레드가 추론 완료까지 대기 |
| **Sync** (`/vision/sync/`) | HIT | 1회 실측 | **18** | `NULL` | **18** | Redis 캐시 적중, 모델 연산 완전 생략 |
| **Async** (`/vision/async/`) | MISS | 5회 중앙값 | **40** (접수) | 87.4 | 1,200 | HTTP 202 즉시 반환 후 1초 폴링으로 완료 조회 |
| **Async** (`/vision/async/`) | HIT | 1회 실측 | **39** (접수) | `NULL` | 1,040 | 접수 즉시 반환, 워커 캐시 적중 |

> **트레이드오프 해석:** 비동기 전환으로 모델 추론 자체가 빨라진 것이 아니라, 무거운 추론을 워커로 분리해 **HTTP 접수 응답을 80.95% 단축**했습니다. 반면 최종 결과 확인(1,200 ms)은 브라우저 1초 폴링 인터벌 때문에 동기보다 길어지므로, 저지연 단건 요청은 Sync + Cache, 대용량·동시 트래픽은 Async 큐 구조가 적합함을 실측으로 확인했습니다.

![지연시간 및 캐시 가속 비교 차트](reports/figures/perf_comparison.png)

---

## 2. 시스템 아키텍처 및 학습 곡선

![시스템 아키텍처](reports/figures/architecture.png)

<details>
<summary><b>ResNet-18 파인튜닝 학습 곡선 및 실행 UI 증빙 보기</b></summary>
<br/>

| 학습 손실·정확도 곡선 (`training_curves.png`) | 동기/비동기 실측 비교 (`sync_async_compare.jpg`) |
| :---: | :---: |
| ![학습 곡선](reports/figures/training_curves.png) | ![동기 비동기 비교](reports/evidence/sync_async_compare.jpg) |

| 동기 추론 화면 (`ui_sync.png`) | 비동기 추론 화면 (`ui_async.png`) |
| :---: | :---: |
| ![동기 UI](reports/evidence/ui_sync.png) | ![비동기 UI](reports/evidence/ui_async.png) |

</details>

---

## 3. 기술 보고서 인덱스 (`reports/`)

설계부터 성능 실측, 장애·오류 테스트까지 8종의 기술 문서를 저장소에 함께 정리했습니다.

| 번호 | 문서 | 핵심 내용 |
| :---: | :--- | :--- |
| 01 | [Fine-Tuning 결과 보고서](reports/01_FineTuning_%EA%B2%B0%EA%B3%BC%EB%B3%B4%EA%B3%A0%EC%84%9C.md) | 데이터 분할(Train 1,034 / Val 133 / Test 128), Epoch 1~3 학습 로그, Best Val 76.69% |
| 02 | [시스템 아키텍처](reports/02_%EC%8B%9C%EC%8A%A4%ED%85%9C_%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98.md) | FastAPI · Celery · Redis · PostgreSQL 구성 및 요청 분기 구조 |
| 03 | [API 명세서](reports/03_API_%EB%AA%85%EC%84%B8%EC%84%9C.md) | `/health`, `/vision/sync/`, `/vision/async/` 입출력 스펙 및 상태 코드 |
| 04 | [DB 구조 및 작업 이력](reports/04_DB_%EA%B5%AC%EC%A1%B0_%EC%9E%91%EC%97%85%EC%9D%B4%EB%A0%A5.md) | PostgreSQL `image_jobs` 스키마 및 상태 전이(`queued → done/failed`) |
| 05 | [AI 버튼 처리 흐름](reports/05_AI%EB%B2%84%ED%8A%BC_%EC%B2%98%EB%A6%AC%ED%9D%90%EB%A6%84.md) | 클라이언트 업로드 → 접수 → 폴링 → 결과 렌더링 시퀀스 |
| 06 | [성능 비교 보고서](reports/06_%EC%84%B1%EB%8A%A5%EB%B9%84%EA%B5%90_%EB%B3%B4%EA%B3%A0%EC%84%9C.md) | Sync vs Async, MISS 5회·HIT 1회 실측치 및 트레이드오프 분석 |
| 07 | [기능 테스트 및 오류 분석](reports/07_%EA%B8%B0%EB%8A%A5%ED%85%8C%EC%8A%A4%ED%8A%B8_%EC%98%A4%EB%A5%98%EB%B6%84%EC%84%9D.md) | 손상 이미지, 미존재 job_id, 워커 중단 시 장애 대응 및 `pytest` 검증 |
| 08 | [최종 기술 보고서](reports/08_%EC%B5%9C%EC%A2%85%EA%B8%B0%EC%88%A0%EB%B3%B4%EA%B3%A0%EC%84%9C.md) | 전체 아키텍처·성능·검증 결과 종합 요약 |

- 원본 측정 CSV: [`reports/data/timings.csv`](reports/data/timings.csv)
- 학습 메타데이터: [`reports/training_report.json`](reports/training_report.json)

---

## 4. 실행 방법

### 1) 환경 준비 및 인프라 실행
```bash
cp .env.example .env
python -m venv .venv
source .venv/bin/activate  # Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -r requirements.txt

# Redis(6379), PostgreSQL(5432) 컨테이너 기동
docker compose up -d
docker compose exec redis redis-cli ping  # PONG 확인
```

### 2) 모델 학습 (또는 사전 학습 가중치 배치)
- `dataset/train/`, `dataset/val/`, `dataset/test/`에 3클래스(`angular_leaf_spot`, `bean_rust`, `healthy`) 이미지 배치 후 실행:
```bash
python training/finetune.py
# 생성 경로: artifacts/beans_resnet18/ (.env의 MODEL_PATH=artifacts/beans_resnet18)
```
> 대용량 데이터셋 및 모델 가중치(`model.safetensors`)는 용량 관리 정책상 Git에 포함하지 않았습니다.

### 3) Celery Worker & FastAPI 서버 기동
```bash
# 터미널 1: Celery 비동기 워커
celery -A ai.celery_app:celery_app worker --loglevel=info --pool=solo --concurrency=1

# 터미널 2: FastAPI 웹 서버
uvicorn main:app --reload
```

### 4) 주요 접속 주소 & 엔드포인트
- **동기 추론 UI:** `http://127.0.0.1:8000/vision/sync/` (`POST` → `top1`, `all`, `cache_hit`, `inference_ms`)
- **비동기 추론 UI:** `http://127.0.0.1:8000/vision/async/` (`POST` → `202 Accepted` + `job_id`, `GET` → `status=done`)
- **헬스체크:** `http://127.0.0.1:8000/health` (`{"status": "ok"}`)
- **Swagger API 문서:** `http://127.0.0.1:8000/docs`

### 5) 자동화 테스트
```bash
pytest
```

---

## 5. 한계 및 개선 방향

- **모델 정확도 개선 여지:** Head-only 3 Epoch 기준선 학습(`76.69%`)이므로, Backbone 일부 레이어 해제(Full Fine-tuning) 및 데이터 증강을 적용하면 미세 병변·저조도 이미지 분류 성능을 높일 수 있습니다.
- **다중 워커 부하 테스트:** 본 벤치마크는 단일 워커(`--concurrency=1`) 기준 반복 측정 결과이며, 향후 Locust/k6 기반 동시 요청 부하 테스트와 멀티 워커·WebSocket/SSE 푸시 전환(1초 폴링 지연 제거)으로 확장할 수 있습니다.
