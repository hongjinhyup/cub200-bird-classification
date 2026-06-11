# CUB-200 Custom CNN v4 Record

## 1. Experiment Goal

- baseline v3 이후 기준점으로 직접 구현한 custom CNN의 성능을 추가로 개선한다.
- 전이학습 없이 과제 허용 범위 안에서만 성능 향상 요인을 검증한다.
- 이번 v4에서는 `MixStyle`만 추가해 단일 변경 효과를 확인한다.

## 2. Assignment Compliance

- 직접 구현한 CNN 사용: `BirdCNN`
- 전이학습 미사용
- `torchvision.models` 미사용
- `timm` 미사용
- pretrained / weights 미사용
- 외부 이미지 데이터셋 미사용
- 테스트 정답 라벨 참조 미사용

## 3. Dataset Summary

- train samples: `9,430`
- test samples: `2,358`
- num classes: `200`
- train label range: `0 ~ 199`
- missing train images: `0`
- missing test images: `0`

## 4. Data Split and Preprocessing

- split method: `train_test_split(stratify=target, test_size=0.2, random_state=42)`
- train samples: `7,544`
- valid samples: `1,886`
- input size: `224 x 224`
- train transform:
  - `Resize(256)`
  - `RandomCrop(224)`
  - `RandomHorizontalFlip(p=0.5)`
  - `ToTensor()`
  - `Normalize(ImageNet mean/std)`
- valid/test transform:
  - `Resize(256)`
  - `CenterCrop(224)`
  - `ToTensor()`
  - `Normalize(ImageNet mean/std)`

## 5. Model Summary

- model name: `BirdCNN`
- architecture:
  - `ConvBNAct` stem
  - residual stages
  - `MixStyle2D` between stage3 and stage4
  - `AdaptiveAvgPool2d(1)`
  - linear classification head
- batch normalization: applied in convolution blocks and residual blocks
- activation: `GELU`
- classifier: `Linear(512 -> 200)`
- total parameters: `11,308,424`
- trainable parameters: `11,308,424`

## 6. Training Configuration

| Item | Value |
|---|---:|
| Experiment name | `cub200_customcnn_v4_0` |
| Reference experiment | `cub200_resnet34_baseline_v3` |
| Input size | `224` |
| Batch size | `32` |
| Epochs | `80` |
| Early stopping patience | `12` |
| Optimizer | `AdamW` |
| Learning rate | `3e-4` |
| Weight decay | `1e-4` |
| Label smoothing | `0.05` |
| Scheduler | `CosineAnnealingLR` |
| AMP | `True` |
| Gradient clipping | `1.0` |
| Dropout | `0.3` |
| MixStyle | `ON` |
| MixStyle p | `0.5` |
| MixStyle alpha | `0.2` |
| TTA | `OFF` |

## 7. Current Training Progress

### 7.1 Observed Epoch Logs

| Epoch | Train Loss | Train Acc | Valid Loss | Valid Acc | LR | Time |
|---|---:|---:|---:|---:|---:|---:|
| 1 | 5.1998 | 0.0144 | 4.8181 | 0.0292 | 0.000300 | 47.5s |
| 2 | 4.8548 | 0.0266 | 4.5590 | 0.0355 | 0.000300 | 27.1s |
| 3 | 4.5922 | 0.0422 | 4.2952 | 0.0684 | 0.000299 | 26.8s |
| 4 | 4.3724 | 0.0643 | 4.0655 | 0.1071 | 0.000298 | 27.0s |
| 5 | 4.1737 | 0.0900 | 3.8902 | 0.1410 | 0.000297 | 27.1s |
| 6 | 4.0092 | 0.1129 | 3.6630 | 0.1691 | 0.000296 | 26.9s |
| 7 | 3.8483 | 0.1402 | 3.5800 | 0.1962 | 0.000294 | 27.0s |
| 8 | 3.6663 | 0.1746 | 3.3696 | 0.2301 | 0.000293 | 27.7s |
| 9 | 3.5362 | 0.1917 | 3.2496 | 0.2381 | 0.000291 | 27.1s |
| 10 | 3.4321 | 0.2190 | 3.1588 | 0.2704 | 0.000289 | 27.2s |

### 7.2 Best Observed Values So Far

- best valid accuracy so far: `0.2704`
- best valid loss so far: `3.1588`
- best epoch so far: `10`
- current train-valid acc gap at epoch 10: `-0.0514`

### 7.3 Runtime Estimate

- first epoch is slower due to startup overhead
- steady-state epoch time is about `27s`
- 10-epoch cumulative time is about `291.4s`
- estimated 80-epoch runtime is about `38~40 minutes`
- early stopping may end the run before 80 epochs if validation stops improving

## 8. Output Artifacts

- best model checkpoint: `cub200_customcnn_v4_0_best.pth`
- training history: `cub200_customcnn_v4_0_training_history.csv`
- experiment summary: `cub200_customcnn_v4_0_experiment_summary.csv`
- loss curve: `cub200_customcnn_v4_0_loss_curve.png`
- accuracy curve: `cub200_customcnn_v4_0_accuracy_curve.png`
- overfitting check graph: `cub200_customcnn_v4_0_overfitting_check.png`
- submission file: `cub200_customcnn_v4_0_submission.csv`
- Kaggle upload file: `submission.csv`

## 9. Current Interpretation

- early learning trend is positive
- validation accuracy is improving steadily
- validation loss is decreasing steadily
- model is not showing obvious overfitting in the first 10 epochs
- current accuracy is still low for final submission quality, so the final result should be judged after the full run

## 10. Final Report Checklist

- 기본 CNN 구조 설명
- 전처리 방법 설명
- 입력 크기 설정 근거
- train/validation split 방법
- optimizer, learning rate, batch size, epoch 수
- 실험 조건 설명
- epoch별 accuracy/loss 그래프
- 과적합 판단 그래프
- best epoch와 best validation score
- Kaggle 제출 파일명과 버전

## 11. Status

- notebook run: in progress
- final validation result: pending
- final Kaggle score: pending
- report draft readiness: partial
