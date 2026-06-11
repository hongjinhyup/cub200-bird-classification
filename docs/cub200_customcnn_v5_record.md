# CUB-200 Custom CNN v5 Record

## 1. Experiment Goal

- v4에서 확인한 custom CNN의 안정성을 바탕으로 3-fold 교차검증을 수행한다.
- 보고서용 안정성 확인이 목적이므로 fold별 결과 분산과 평균 성능을 함께 확인한다.
- 각 fold는 짧은 epoch로 돌려 장기 학습 비용을 줄인다.

## 2. Design Choice

- fold count: `3`
- epochs per fold: `25`
- split method: `StratifiedKFold`
- submission: fold별 best checkpoint 앙상블

## 3. Base Lineage

- base notebook: `notebooks/kaggle/cub200_customcnn_v4_0.ipynb`
- smoke validation: `notebooks/local/cub200_customcnn_smoke.ipynb`
- v4.0 smoke run에서 Kaggle 경로, 데이터 로드, 모델 forward, submission 생성이 모두 정상 동작함을 확인한 뒤 v5로 확장한다.

## 4. Assignment Compliance

- 직접 구현한 CNN 사용: `BirdCNN`
- 전이학습 미사용
- `torchvision.models` 미사용
- `timm` 미사용
- pretrained / weights 미사용
- 외부 이미지 데이터셋 미사용
- 테스트 정답 라벨 참조 미사용

## 5. Training Plan

| Item | Value |
|---|---:|
| Experiment name | `cub200_customcnn_v5` |
| Reference experiment | `cub200_customcnn_v4_0` |
| Input size | `224` |
| Batch size | `32` |
| Folds | `3` |
| Epochs per fold | `25` |
| Early stopping patience | `6` |
| Optimizer | `AdamW` |
| Learning rate | `3e-4` |
| Weight decay | `1e-4` |
| Label smoothing | `0.05` |
| Scheduler | `CosineAnnealingLR` |
| AMP | `True` |
| Gradient clipping | `1.0` |
| Dropout | `0.3` |
| MixStyle | `ON` |
| TTA | `OFF` |

## 6. Expected Outputs

- `cub200_customcnn_v5_fold1_best.pth`
- `cub200_customcnn_v5_fold2_best.pth`
- `cub200_customcnn_v5_fold3_best.pth`
- `cub200_customcnn_v5_training_history.csv`
- `cub200_customcnn_v5_fold_summary.csv`
- `cub200_customcnn_v5_experiment_summary.csv`
- `cub200_customcnn_v5_loss_curve.png`
- `cub200_customcnn_v5_accuracy_curve.png`
- `cub200_customcnn_v5_overfitting_check.png`
- `cub200_customcnn_v5_submission.csv`
- `submission.csv`

## 7. Report Usage

- fold별 best validation accuracy와 loss를 비교한다.
- fold 간 분산으로 안정성을 판단한다.
- 평균 성능과 표준편차를 함께 보고서에 기재한다.
- fold별 overfitting gap을 통해 일반화 상태를 설명한다.

## 8. Status

- notebook: created
- execution: pending
- final metrics: pending
- report draft readiness: high
