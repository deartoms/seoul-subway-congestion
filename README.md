# 서울 지하철 승객 수 및 혼잡도 예측 시스템

> 서울 지하철 2호선 주요 10개 역의 시간대별 승객 수를 예측하고 혼잡도 정보를 제공하는 FastAPI 기반 웹 서비스

**5인 팀 프로젝트 | 개인 담당: Database · Backend API · Machine Learning**

## 1. 프로젝트 소개

서울시 지하철 승하차 데이터와 날씨, 공휴일, 상권 매출, 생활인구, 행사, 학교 데이터를 활용해 역·날짜·시간별 승객 수를 예측하는 서비스입니다. 사용자는 예측 결과와 혼잡도를 확인하고 관심 역과 예측 기록을 관리할 수 있습니다.

![예측 화면](img/predict_play.jpg)

## 2. 나의 역할 및 기여도

| 담당 업무 | 구현 및 참여 내용 |
|---|---|
| ERD 설계 | 사용자, 지하철역, 외부 환경 데이터 및 예측 기록의 테이블 관계 설계 |
| 데이터 전처리 및 DB 적재 | 외부 데이터를 전처리하고 MySQL에 적재하는 작업 참여 |
| 승객 수·혼잡도 예측 API | 역·날짜·시간 조건을 기반으로 예측 결과를 제공하는 API 개발 |
| 예측 기록 API | 사용자별 예측 결과 저장 및 조회 기능 개발 |
| 관심 역 API | 관심 역 등록·조회·삭제 기능 개발 |
| XGBoost 모델 학습 | 승객 수 회귀 예측 모델 학습 및 모델 비교 실험 참여 |

## 3. 기술 스택

| 영역 | 기술 |
|---|---|
| Backend | Python, FastAPI, Pydantic, Uvicorn |
| Database | MySQL, SQLAlchemy, PyMySQL |
| Machine Learning | Pandas, NumPy, Scikit-learn, XGBoost, LightGBM |
| 실험 관리 및 최적화 | MLflow, Optuna |
| Frontend | HTML, CSS, JavaScript |
| 배포 및 협업 | Railway, Git, GitHub |

## 4. 시스템 구조

```mermaid
flowchart TD
    A[공공데이터] --> B[데이터 전처리 및 적재]
    B --> C[(MySQL)]
    C --> D[학습 데이터 및 Feature 생성]
    D --> E[모델 학습 및 비교]
    E --> F[최종 LightGBM 모델]
    C --> G[FastAPI]
    F --> G
    G --> H[사용자 웹 서비스]
    G --> C
```

## 5. 데이터베이스 설계

![ERD](img/subway_erd.png)

사용자별 예측 기록 및 관심 역을 관리하고, 지하철역을 기준으로 시간대별 승객 수와 외부 환경 데이터를 연결하는 구조입니다.

관련 코드: [ORM 모델](models/models.py) · [데이터 적재](data/insert/) · [학습 데이터 조회](data/processed/training_data.py)

## 6. 주요 담당 API

| Method | Endpoint | 설명 |
|---|---|---|
| POST | `/api/predict` | 역·날짜·시간 기반 승객 수 및 혼잡도 예측 |
| GET | `/prediction-history/me` | 사용자별 예측 기록 조회 |
| GET | `/favorites` | 관심 역 목록 조회 |
| POST | `/favorites` | 관심 역 등록 |
| DELETE | `/favorites/{favorite_id}` | 관심 역 삭제 |

관련 코드: [예측 라우터](routers/predict.py) · [사용자 라우터](routers/user.py) · [관심 역 라우터](routers/favorite.py)

## 7. 머신러닝 개발 및 팀 성과

개인 담당 모델은 XGBoost이며, 팀에서는 LinearRegression, RandomForest, XGBoost, LightGBM 및 앙상블을 비교했습니다. 최종 서비스 모델은 Validation RMSLE를 기준으로 LightGBM v10을 선정했습니다.

| 항목 | 팀 전체 결과 |
|---|---:|
| 전체 조회 데이터 | 290,522행 |
| 대상 역 | 10개 |
| 최종 입력 Feature | 47개 |
| 개발 데이터 | 2022~2024년 |
| 최종 Hold-out | 2025년 |
| Validation RMSLE | 0.170042 |
| Hold-out RMSLE | 0.165954 |

![모델 비교](img/Validation.png)
![최종 평가](img/2025_Hold-out.png)

위 성능 수치는 팀 최종 LightGBM 모델의 결과이며, 개인 XGBoost 모델의 성능을 의미하지 않습니다.

## 8. 서비스 화면

| 메인 | 예측 |
|---|---|
| ![메인](img/main.jpg) | ![예측](img/predict.jpg) |
| **마이페이지** | **관리자** |
| ![마이페이지](img/mypage.png) | ![관리자](img/admin.jpg) |

## 9. 프로젝트 실행 안내

```bash
python -m venv .venv
pip install -r requirements.txt
```

가상환경 활성화 후 의존성을 설치하고 `.env.example`을 참고해 `.env`에 DB 및 API 환경변수를 설정해야 합니다. JWT 인증에는 별도의 `SECRET_KEY`가 필요합니다.

```bash
uvicorn main:app --reload
```

Swagger: `http://localhost:8000/docs`

원본 데이터, 학습된 모델 파일 및 실제 DB 환경은 이 저장소에 포함되지 않으므로 전체 기능 실행에는 별도 데이터 적재 및 모델 준비가 필요합니다. 현재 복사본의 실행 및 기존 Railway 배포 상태는 재검증하지 않았습니다.

## 10. 프로젝트 출처 및 상세 문서

본 저장소는 5인 팀 프로젝트를 개인 포트폴리오 목적으로 정리한 복사본입니다. 전체 소스코드와 최종 모델 성과는 팀 공동 결과물이며, 개인 담당 범위는 위 기여도 항목에 구분했습니다.

- [원본 팀 저장소](https://github.com/KWU-Subway/sub_project)
- [기존 팀 README 및 상세 실험 기록](README_TEAM.md)
