# CUB-200 보고서 작성 규칙

이 문서는 CUB-200 조류 이미지 분류 과제의 보고서 초안 작성 기준을 정리한 것이다.

## 1. 보고서 목적

- CUB-200 조류 이미지 분류 문제에 대해 직접 구현한 CNN 모델의 실험 과정을 설명한다.
- 단순 점수 나열이 아니라, 왜 해당 모델과 설정을 선택했는지 비교 근거를 남긴다.
- 최종 제출 버전은 Kaggle 점수와 함께 실험 재현이 가능해야 한다.

## 2. 필수 포함 항목

- 문제 개요와 과제 목적
- 데이터셋 설명
- 제공 파일 목록
- 폴더 구조
- train/test/sample_submission 파일 설명
- label 범위와 제출 형식
- 이미지 전처리 방식
- 입력 이미지 크기 실험
- train/validation split 방식
- 모델 구조 요약
- 학습 설정
- 성능 개선 실험 조건
- 실험별 Accuracy와 Loss
- 실험별 학습 시간
- Accuracy 그래프
- Loss 그래프
- 과적합 판단 그래프
- 최종 모델 선택 이유
- Kaggle 제출 점수
- 최종 제출 파일명과 버전 번호

## 3. 데이터 기술 규칙

- `train_images/`, `test_images/`, `train_labels.csv`, `test.csv`, `sample_submission.csv`를 명시한다.
- `train_labels.csv`의 컬럼은 `id`, `image_path`, `label` 순서 기준으로 설명한다.
- `test.csv`의 컬럼은 `id`, `image_path`로 설명한다.
- `sample_submission.csv`의 컬럼은 `id`, `label`로 설명한다.
- label 범위는 `0 ~ 199`로 명시한다.
- 제출 파일도 `id`, `label` 두 컬럼만 포함해야 한다.

## 4. 모델 및 실험 규칙

- 직접 구현한 CNN만 사용한다.
- 전이학습, 사전학습 모델, `torchvision.models`, `timm`은 사용하지 않는다.
- 외부 이미지 데이터셋은 사용하지 않는다.
- 테스트 정답 라벨을 참조하지 않는다.
- 실험 조건은 표로 정리한다.
- 성능 비교는 동일한 데이터 split과 동일한 평가 기준으로 수행한다.

## 5. 그래프 및 결과 표기 규칙

- Accuracy 그래프는 train/valid를 같은 그림에서 비교한다.
- Loss 그래프는 train/valid를 같은 그림에서 비교한다.
- 과적합 판단 그래프는 train-valid gap 또는 유사 지표로 표시한다.
- 실험별 학습 시간은 초 또는 분 단위로 함께 적는다.
- 결과가 여러 실험이면 best metric만 쓰지 말고 변화 방향을 같이 적는다.

## 6. 보고서 문장 규칙

- 문장은 짧고 기술적으로 쓴다.
- 결과는 해석과 함께 쓴다.
- 추정은 추정이라고 명시한다.
- 모호한 표현보다 구체적인 수치와 조건을 우선한다.
- `내가`처럼 주관이 강한 표현은 피하고 중립적인 기술 문체를 유지한다.

## 7. 보고서 권장 구성

1. Overview
2. Dataset Description
3. Model and Training Setup
4. Experiments
5. Results
6. Analysis
7. Final Submission
8. Conclusion

## 8. 최종 점검 체크리스트

- 기본 CNN 구조가 설명되어 있는가
- 데이터 전처리와 입력 크기 근거가 있는가
- split 방식이 명시되어 있는가
- optimizer, learning rate, batch size, epoch 수가 적혀 있는가
- 실험별 Accuracy/Loss/시간이 있는가
- 그래프가 포함되어 있는가
- 최종 모델 선택 이유가 있는가
- Kaggle 제출 점수와 버전 번호가 적혀 있는가
- submission.csv 파일명과 컬럼 형식이 맞는가

