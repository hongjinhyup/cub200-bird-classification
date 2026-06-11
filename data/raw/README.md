# Raw Data Placement

이 폴더에는 CUB-200 데이터셋 원본을 넣는다.

## 기대 구조

### Metadata 방식

```text
data/raw/CUB_200_2011/
├── images/
├── images.txt
├── image_class_labels.txt
└── train_test_split.txt
```

### Folder 방식

```text
data/raw/
├── train/
│   ├── class_001/
│   └── class_002/
└── test/
    ├── test_00000.jpg
    └── test_00001.jpg
```

## 주의

- 현재 저장소에는 원본 이미지가 아직 없다.
- 실제 baseline 실행은 데이터가 이 위치에 들어와야 가능하다.
- `experiments/baseline/train_actual.ipynb`가 이 구조를 기준으로 동작한다.

