# CUB-200 Report Status

최종 기준: `cub200_customcnn_v4_1`

## 1. 현재 상태

- 최종 모델: `v4.1`
- 실행 노트북: `notebooks/kaggle/cub200_customcnn_v4_1.ipynb`
- 비교 기준 산출물 경로: `assets/v4.0_results`
- 최종 산출물 경로: `assets/v4.1_results`
- Kaggle 실행 상태: 완료
- 현재 상태: 최종 산출물 생성 완료
- 마지막 확인 epoch: `80/80`
- 최고 검증 정확도: `0.6734`
- 최저 검증 손실: `2.0507`
- 최적 epoch: `78`
- 총 학습 시간: `66.59 min`
- 최종 제출 점수: `0.6690240`
- 최종 결과 CSV: `v4.1` 산출물로 확보됨
- 그래프 이미지: `v4.1` 산출물로 확보됨
- 보고서 초안: 진행 중

## 2. 보고서 초안 파일

- draft: `docs/cub200_customcnn_v4_1_report_draft.md`
- writing rules: `docs/reporting_guidelines.md`
- style reference: `~/Downloads/[2026-1][딥러닝-002 분반] 23013445_홍진협 (2).pdf`
- writing style: 과제1 만점 보고서처럼 짧은 서술문 + 표 + 해석 문장 구조

## 3. 필요한 입력 산출물

- v4.0 downloaded outputs from `assets/v4.0_results`
- v4.0 reference graphs:
  - `assets/v4.0_results/cub200_customcnn_v4_0_accuracy_curve.png`
  - `assets/v4.0_results/cub200_customcnn_v4_0_loss_curve.png`
  - `assets/v4.0_results/cub200_customcnn_v4_0_overfitting_check.png`
- v4.1 final outputs from `assets/v4.1_results`
- final `submission.csv`
- `cub200_customcnn_v4_1_training_history.csv`
- `cub200_customcnn_v4_1_experiment_summary.csv`
- `cub200_customcnn_v4_1_training_dashboard.png`
- `cub200_customcnn_v4_1_submission.csv`
- final Kaggle submission score

## 4. 작성 체크리스트

- 개요
- 데이터셋 설명
- 모델 및 학습 설정
- 실험 기록
- 결과
- 해석
- 최종 제출
- 결론

## 5. `CNN-project-2` 로그 기반 작성 계획

### 5.1 개요

- 문제 정의는 `reports/final_report_draft.md`의 1장 구조를 참고한다.
- 과제 제한사항은 `README.md`와 `reporting_guidelines.md` 기준으로 정리한다.
- `v4.1` 선택 이유는 `v4` 대비 regularization 강화와 generalization 개선으로 쓴다.

### 5.2 사전 실험

- `CNN-project-2` 초기 로그는 본문 앞쪽의 보조 섹션으로만 넣는다.
- 입력 크기, optimizer/lr, batch size, pooling, early stopping, epoch extension, final candidate trace를 요약한다.
- 수치 전문 표는 최소화하고, 최종 `v4.1` 설계로 이어진 근거만 남긴다.

### 5.3 데이터셋 설명

- 제공 파일 목록과 label 범위는 `reporting_guidelines.md`의 필수 항목을 따른다.
- 이미지 입력 크기 변경 실험은 `experiments/exp_001_input_size/record.md`의 기록 흐름을 참고한다.
- `train_images/`, `test_images/`, `train_labels.csv`, `test.csv`, `sample_submission.csv`의 역할을 각각 서술한다.

### 5.4 모델 및 학습 설정

- 모델 구조는 `BirdCNN`, `SE Block`, `MixStyle`의 조합으로 설명한다.
- 학습 설정 표에는 input size, batch size, epoch, optimizer, lr, dropout, label smoothing, scheduler, AMP, gradient clipping을 넣는다.
- 제약 준수 여부 표를 별도로 둔다.

### 5.5 실험 기록

- 실험 순서는 `inputsize -> augmentation -> optimizer/lr -> batch size -> depth -> regularization -> pooling -> early stopping -> epoch extension -> final candidate` 흐름으로 잡는다.
- 이 흐름은 `logs/INDEX.md`의 Phase A 인덱스 구조를 그대로 반영한다.
- 비교 기준은 `v4.0_results`와 `v4.1` 최종 결과다.

### 5.6 결과

- `v4.0_results`의 그래프는 비교용 reference로 유지한다.
- `v4.1_results`의 training dashboard를 최종 figure로 사용한다.
- `v4.1` 결과는 best epoch, best val acc/loss, total training time, submission score를 같은 표에 채운다.
- `submission.csv` 버전과 Kaggle score는 최종 제출 섹션에 별도 기입한다.

### 5.7 해석

- `exp_010_final_candidate/record.md`와 `submission_final_candidate_training_log.md`의 서술 방식처럼 비교 결과를 해석한다.
- 동일 조건에서 더 나은 validation accuracy, 더 낮은 validation loss, 더 작은 fold/epoch 변동을 우선 근거로 쓴다.
- 과적합 여부는 train-valid gap과 loss 추세로 설명한다.
- 과제1 보고서 톤을 따라, 결과만 나열하지 말고 실험 선택 이유와 다음 실험으로 넘어간 이유를 함께 적는다.

### 5.8 최종 제출

- `submission.csv` 파일명, Kaggle 제출 버전, Public score를 반드시 적는다.
- 제출 파일의 label 범위와 컬럼 형식도 다시 확인한다.

### 5.9 상태 갱신 규칙

- `v4.1` 최종 결과 CSV와 그래프가 들어오면 `report_status.md`의 `pending` 항목을 실제 수치로 교체한다.
- 비교용 `v4.0_results`는 로컬 reference로 유지한다.

## 6. 완료 기준

- final CSV and graph images are attached
- v4.0 reference output from `assets/v4.0_results` is available for comparison
- report draft is filled with actual v4.1 metrics
- submission version and Kaggle score are written
- report is consistent with `reporting_guidelines.md`
- report tone follows the experiment-log style of the assignment1 full-score report
