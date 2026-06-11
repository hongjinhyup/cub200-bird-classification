# CUB-200-2011

직접 구현한 CNN으로 CUB-200 조류 이미지 분류를 수행하는 실험 프로젝트다.

## 구성

- `notebooks/local/cub200_customcnn_smoke.ipynb`: 로컬 smoke 검증용 노트북
- `notebooks/local/cub200_customcnn_v4_1_local.ipynb`: 로컬 v4.1 비교 실험 노트북
- `notebooks/kaggle/cub200_customcnn_v4_0.ipynb`: Kaggle 실행용 실험 노트북
- `notebooks/kaggle/cub200_customcnn_v4_1.ipynb`: v4 개선 실험 노트북
- `notebooks/kaggle/cub200_customcnn_v4_1_smoke.ipynb`: v4.1 Kaggle smoke 검증용 노트북
- `notebooks/kaggle/cub200_customcnn_v5.ipynb`: 3-fold 안정성 확인용 실험 노트북
- `docs/cub200_customcnn_v4_0_record.md`: 실험 기록
- `docs/cub200_customcnn_v4_1_record.md`: v4.1 실험 기록
- `docs/cub200_customcnn_v5_record.md`: v5 설계/기록
- `docs/reporting_guidelines.md`: 보고서 작성 규칙
- `docs/report_status.md`: 보고서 진행 상태
- `docs/cub200_customcnn_v4_1_report_draft.md`: v4.1 보고서 초안
- `docs/guides/kaggle_submission_guide.pdf`: Kaggle 제출 가이드
- `requirements.txt`: 실행 의존성

## 디렉터리 구조

```text
CUB-200-2011/
├── data/
│   └── raw/
│       └── CUB_200_2011/
├── docs/
│   ├── cub200_customcnn_v4_0_record.md
│   ├── cub200_customcnn_v4_1_record.md
│   ├── cub200_customcnn_v5_record.md
│   ├── reporting_guidelines.md
│   └── guides/
├── notebooks/
│   ├── local/
│   │   ├── cub200_customcnn_smoke.ipynb
│   │   └── cub200_customcnn_v4_1_local.ipynb
│   └── kaggle/
│       ├── cub200_customcnn_v4_0.ipynb
│       ├── cub200_customcnn_v4_1.ipynb
│       └── cub200_customcnn_v5.ipynb
├── outputs/
├── logs/
└── requirements.txt
```

## 실행 구분

- 로컬 실험용
  - `notebooks/local/cub200_customcnn_smoke.ipynb`
  - `notebooks/local/cub200_customcnn_v4_1_local.ipynb`
  - 원본 CUB 데이터는 `data/raw/CUB_200_2011/`를 사용한다.
- Kaggle 실험용
  - `notebooks/kaggle/cub200_customcnn_v4_0.ipynb`
  - `notebooks/kaggle/cub200_customcnn_v4_1.ipynb`
  - `notebooks/kaggle/cub200_customcnn_v4_1_smoke.ipynb`
  - `notebooks/kaggle/cub200_customcnn_v5.ipynb`
  - Kaggle Input의 `train_labels.csv`, `test.csv`, `sample_submission.csv`를 사용한다.

## 제출 메모

- Kaggle Input에서 `train_labels.csv`, `test.csv`, `sample_submission.csv` 경로를 노트북에 직접 반영한다.
- 제출 파일은 `sample_submission.csv`와 동일한 형식의 `submission.csv`로 저장한다.
- Save Version으로 전체 셀 실행 후 Output에서 제출 파일을 확인한다.

## 핵심 제약

- 전이학습 금지
- pretrained 모델 금지
- `torchvision.models` / `timm` 사용 금지
- 외부 이미지 데이터셋 사용 금지
- 테스트 정답 참조 금지

## 데이터 형식

- `train_images/`
- `test_images/`
- `train_labels.csv`
- `test.csv`
- `sample_submission.csv`

## 제출 형식

- `submission.csv`
- 컬럼: `id`, `label`
- label 범위: `0 ~ 199`
