# CUB-200 Custom CNN v4.1 보고서 초안

## 1. 개요

본 과제는 CUB-200 조류 이미지 200개 클래스를 분류하는 CNN 기반 이미지 분류 문제이다.  
최종 기준 모델은 `cub200_customcnn_v4_1`이며, `v4`에서 관찰된 과적합 경향을 완화하고 일반화 성능을 높이는 방향으로 실험을 진행했다.

보고서 작성 시 비교 기준은 `v4.0_results`로 두었고, 해당 결과물은 `assets/v4.0_results` 경로에서 참조하도록 정리했다.

이번 보고서는 과제1 보고서와 같은 방식으로 구성했다. 먼저 과제 개요와 데이터 조건을 정리하고, 이후 사전 실험에서 확인한 하이퍼파라미터 경향을 정리한 뒤, `v4.1` 최종 설정과 결과를 순서대로 기록한다. 실험 서술은 한 번에 결론만 쓰기보다, 어떤 조건을 먼저 확인했고 어떤 기준으로 다음 실험으로 넘어갔는지를 드러내는 방식으로 작성한다.

최종 결과물은 `assets/v4.1_results`에 정리해 두었고, 이 중 `cub200_customcnn_v4_1_training_dashboard.png`를 최종 결과 figure로 사용한다.

## 2. 사전 실험 기록

이 절은 `CNN-project-2`에 남아 있는 초기 실험 로그를 정리한 부분이다.  
이 실험들은 `v4.1`의 직접 결과가 아니라, 입력 크기, optimizer, batch size, pooling, early stopping, epoch 확장 같은 설정을 정하기 위한 사전 탐색 기록으로 사용했다.

사전 실험의 목적은 성능 최고점을 찾는 것보다, 이후 `v4.1` 본 실험에서 사용할 기준값을 좁히는 데 있었다. 따라서 각 실험은 단일 요소를 먼저 확인하고, 이후 조합 후보를 정하는 흐름으로 진행했다.

### 2.1 입력 크기 탐색

| 입력 크기 | 학습 정확도 | 검증 정확도 | 검증 손실 | 학습 시간 |
|---|---:|---:|---:|---:|
| 128x128 | 0.0102 | 0.0183 | 5.1636 | 54.64 sec |
| 224x224 | 0.0094 | 0.0167 | 5.1714 | 126.16 sec |
| 256x256 | 0.0104 | 0.0175 | 5.1763 | 159.00 sec |

- 128x128은 가장 빠르게 끝났고, smoke 수준에서 가장 먼저 확인할 수 있는 설정이었다.
- 224x224는 기준 입력 크기로 유지할 수 있었지만, 시간 대비 성능 이득은 크지 않았다.
- 256x256은 학습 시간이 길어졌지만 성능 개선이 분명하지 않았다.

이 결과를 기준으로, 이후 실험에서는 224x224를 기본 입력 크기로 두고 학습 설정의 다른 축을 먼저 조정하는 방향으로 이어갔다.

### 2.2 최적화 기법과 학습률 탐색

| 최적화 기법 | 학습률 | 학습 정확도 | 검증 정확도 | 검증 손실 | 학습 시간 | 비고 |
|---|---:|---:|---:|---:|---:|---|
| Adam | 1e-3 | 0.0117 | 0.0200 | 5.1672 | 113.80 sec | 가장 무난 |
| AdamW | 1e-3 | 0.0117 | 0.0200 | 5.1673 | 115.04 sec | 거의 동일 |
| SGD+momentum | 1e-3 | 0.0069 | 0.0142 | 5.2890 | 116.72 sec | 상대적으로 불안정 |

- Adam 계열이 SGD보다 초기 수렴이 안정적이었다.
- 이후 실험의 기본 optimizer는 Adam 또는 AdamW 계열로 가져가는 것이 합리적이었다.

학습 안정성과 재현성을 함께 고려했을 때, SGD보다는 Adam 계열이 이번 문제에 더 잘 맞는다는 판단을 남길 수 있었다.

### 2.3 배치 크기, 풀링, 조기 종료 기록

| 항목 | 확인된 설정 | 근거 |
|---|---|---|
| Batch size | 32 | `0.0200` val acc, `5.1672` val loss, `116.30 sec` |
| Pooling | max pooling | val acc `0.0158`, val loss `5.1825` |
| Early stopping | extended 5 epochs | val acc `0.0259`, val loss `4.9643` |

- batch size 32는 속도와 일반화의 균형이 가장 무난했다.
- max pooling은 이번 조건에서 가장 안정적으로 동작했다.
- patience 1 수준의 조기 종료는 너무 빨리 멈추는 경향이 있어, 더 긴 epoch 확인이 필요했다.

즉, 초기 실험에서는 학습을 급하게 종료하는 설정보다, 충분한 epoch을 확보한 뒤 검증 추세를 보고 판단하는 방식이 더 적절하다는 점을 확인했다.

### 2.4 깊이 확장과 최종 후보 기록

| 후보 | 깊이 | 드롭아웃 | 평균 검증 정확도 | 평균 검증 손실 | 폴드당 평균 시간 |
|---|---:|---:|---:|---:|---:|
| baseline 후보 | 3 | 0.3 | 0.0175 | 5.1027 | 231.33 sec |
| final 후보 | 5 | 0.2 | 0.0200 | 5.0335 | 254.17 sec |

- depth 5와 dropout 0.2 조합이 baseline 후보보다 평균 성능과 안정성에서 더 나았다.
- 단일 split 5 epoch 확인에서는 train acc `0.0461`, val acc `0.0450` 수준이었다.
- 20 epoch 확장에서는 best val acc `0.1435`까지 올라가서 추가 학습 여지가 확인됐다.
- 최종 재학습에서는 val acc `0.0667`로 submission 생성 단계까지 이어졌다.

이 시점부터는 구조를 더 얕게 만드는 방향보다, 표현력을 유지하면서 regularization을 조절하고 학습을 충분히 진행하는 방향이 더 타당하다고 판단했다.

## 3. 데이터셋 설명

### 3.1 제공 파일

- `train_images/`
- `test_images/`
- `train_labels.csv`
- `test.csv`
- `sample_submission.csv`

### 3.2 label과 제출 형식

- label 범위: `0 ~ 199`
- 제출 컬럼: `id`, `label`

### 3.3 데이터 배치 방식

- `train_labels.csv`
  - `id`
  - `image_path`
  - `label`
- `test.csv`
  - `id`
  - `image_path`

## 4. 모델 및 학습 설정

### 4.1 모델 요약

- 모델명: `BirdCNN`
- 직접 구현한 CNN만 사용
- 사전학습 백본 미사용
- `MixStyle` 적용
- `SE Block` 적용

### 4.2 전처리

- 입력 크기: `224`
- train transform:
  - Resize
  - RandomCrop
  - HorizontalFlip
  - ColorJitter
  - ToTensor
  - Normalize
  - RandomErasing
- valid/test transform:
  - Resize
  - CenterCrop
  - ToTensor
  - Normalize

### 4.3 분할 방식

- `train_test_split` 사용
- stratified split 적용
- validation ratio: `0.2`

### 4.4 학습 설정

| 항목 | 값 |
|---|---:|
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

## 5. 실험 기록

### 5.1 실험 목표

- 과적합을 줄인다.
- 검증 정확도를 높인다.
- 과제의 직접 구현 CNN 제약을 유지한다.

### 5.2 비교 기준

- 비교 기준: `cub200_customcnn_v4_0`
- 최종 후보: `cub200_customcnn_v4_1`
- 기준 산출물: `v4.0_results`
- 기준 그래프:
  - `assets/v4.0_results/cub200_customcnn_v4_0_accuracy_curve.png`
  - `assets/v4.0_results/cub200_customcnn_v4_0_loss_curve.png`
  - `assets/v4.0_results/cub200_customcnn_v4_0_overfitting_check.png`

비교 기준은 `v4.0`의 최종 결과와 `v4.1`의 최종 결과로 두었다.  
`v4.1`은 단순히 설정을 바꾼 버전이 아니라, `v4.0`에서 확인한 일반화 경향을 바탕으로 regularization과 augmentation을 강화한 후속 실험이라는 점에서 의미가 있다.

### 5.3 제약 준수 여부

| 제약 | 상태 | 비고 |
|---|---|---|
| 직접 구현한 CNN만 사용 | 준수 | `BirdCNN` 사용 |
| 전이학습 미사용 | 준수 | pretrained backbone 없음 |
| `torchvision.models` 미사용 | 준수 | 사용하지 않음 |
| `timm` 미사용 | 준수 | 사용하지 않음 |
| `pretrained=True` / `weights=` 미사용 | 준수 | 사전학습 가중치 미사용 |
| 외부 이미지 데이터셋 미사용 | 준수 | 제공 데이터만 사용 |
| 테스트 정답 라벨 참조 금지 | 준수 | test label 미참조 |
| 제출 형식 준수 | 준수 | `submission.csv`, `id`, `label` |
| label 범위 준수 | 준수 | `0 ~ 199` |

## 6. 결과

### 6.1 학습 기록

- 최적 epoch: `78`
- 최고 검증 정확도: `0.6734`
- 최저 검증 손실: `2.0507`
- 총 학습 시간: `66.59 min`

최적 epoch은 `78`이고, 해당 시점에서 검증 정확도가 가장 높았다.  
최종 epoch에서는 검증 손실이 더 낮게 내려가면서 학습이 끝까지 안정적으로 진행되는 양상을 보였다.

### 6.2 그래프

<table>
  <tr>
    <td align="center">
      <img src="assets/v4.1_results/cub200_customcnn_v4_1_training_dashboard.png" alt="v4.1 training dashboard" width="960" />
    </td>
  </tr>
</table>

### 6.3 최종 제출

- 최종 제출 파일: `submission.csv`
- Kaggle 점수: `0.6690240`
- 저장 버전: `v4.1`
- 비교 기준 아티팩트: `assets/v4.0_results`
- 최종 산출물 경로: `assets/v4.1_results`

제출 결과는 최종 모델의 일반화 성능을 확인하는 마지막 기준이므로, 검증 성능과 함께 기록한다.

## 7. 해석

- `v4.1`은 `v4.0`보다 regularization을 더 강하게 적용한 버전이다.
- 최종 선택은 검증 곡선의 안정성과 제출 점수를 함께 기준으로 판단한다.
- 학습-검증 간 격차가 줄고 검증 손실이 완만하게 감소하면 해당 설정을 우선 채택한다.

결과 해석은 단순히 score 숫자를 적는 방식이 아니라, 어떤 조건에서 검증 곡선이 안정적으로 개선되었는지를 중심으로 정리한다.  
과제1 보고서처럼 실험의 전개와 선택 이유가 함께 보이도록 쓰는 것이 목표이다.

## 8. 결론

- 최종 모델: `cub200_customcnn_v4_1`
- 보고서 상태: `v4.1` 최종 CSV, 그래프 이미지, Kaggle 점수까지 확보 완료
- 비교 기준 상태: `assets/v4.0_results` 로컬 참조 가능
- 최종 산출물 상태: `assets/v4.1_results`

최종 결론은 `v4.1`의 학습 로그와 제출 점수를 반영한 뒤, `v4.0`과의 비교를 포함해 정리한다.  
현재는 실험 기록과 결과를 모두 확보한 상태이므로, 최종 보고서에서는 이를 바탕으로 해석과 결론만 다듬으면 된다.
