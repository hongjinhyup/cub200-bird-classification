# CUB-200 Custom CNN v4.1 Record

## 1. Experiment Goal

- v4에서 관찰된 후반부 과적합 징후를 완화한다.
- 직접 구현한 CNN 제약은 유지하면서, SE Block과 stronger augmentation으로 일반화를 개선한다.
- v5의 3-fold 안정성 확인 전에 single-split 개선 여지를 먼저 점검한다.

## 2. Change Direction

- base: `cub200_customcnn_v4_0`
- focus: regularization 강화
- excluded from v4.1:
  - `Mixup`
  - `CutMix`

## 3. Design Choice

- deeper network: stage2/stage3 depth를 소폭 증가
- SE Block: enabled
- Label Smoothing: 강화
- ColorJitter: enabled
- RandomErasing: enabled
- MixStyle: 유지

## 4. Assignment Compliance

- 직접 구현한 CNN 사용: `BirdCNN`
- 전이학습 미사용
- `torchvision.models` 미사용
- `timm` 미사용
- pretrained / weights 미사용
- 외부 이미지 데이터셋 미사용
- 테스트 정답 라벨 참조 미사용

## 5. Training Configuration

| Item | Value |
|---|---:|
| Experiment name | `cub200_customcnn_v4_1` |
| Reference experiment | `cub200_customcnn_v4_0` |
| Input size | `224` |
| Batch size | `32` |
| Epochs | `80` |
| Early stopping patience | `10` |
| Optimizer | `AdamW` |
| Learning rate | `2.5e-4` |
| Weight decay | `1e-4` |
| Label smoothing | `0.1` |
| Scheduler | `CosineAnnealingLR` |
| AMP | `True` |
| Gradient clipping | `1.0` |
| Dropout | `0.35` |
| MixStyle | `ON` |
| SE Block | `ON` |
| Random Erasing | `ON` |
| Color Jitter | `ON` |
| TTA | `OFF` |

## 6. Expected Behavior

- early epochs should remain similar to v4
- middle/late epochs should show slower overfitting
- validation loss should be less volatile than v4
- validation accuracy should at least match or slightly exceed v4 best if the regularization works

## 7. Outputs

- `cub200_customcnn_v4_1_best.pth`
- `cub200_customcnn_v4_1_training_history.csv`
- `cub200_customcnn_v4_1_experiment_summary.csv`
- `cub200_customcnn_v4_1_loss_curve.png`
- `cub200_customcnn_v4_1_accuracy_curve.png`
- `cub200_customcnn_v4_1_overfitting_check.png`
- `cub200_customcnn_v4_1_submission.csv`
- `submission.csv`

## 8. Status

- notebook: created
- local smoke: passed for model init and forward
- Kaggle execution: pending
- final metrics: pending

## 9. Report Format Rules

- 보고서는 문제 개요, 데이터셋 설명, 모델 및 학습 설정, 실험 결과, 해석, 최종 제출 순서로 구성한다.
- 데이터 설명에는 제공 파일, 폴더 구조, label 범위, 제출 형식을 포함한다.
- 실험 설명에는 기본 CNN 구조, 전처리, 입력 크기, split 방법, optimizer, learning rate, batch size, epoch 수를 포함한다.
- 결과 설명에는 Accuracy, Loss, 학습 시간, 그래프, 과적합 판단을 포함한다.
- 최종 제출에는 선택한 모델의 이유, Kaggle 제출 점수, 제출 파일명과 버전 번호를 명시한다.
- 보고서 문체는 중립적이고 기술적으로 유지한다.
