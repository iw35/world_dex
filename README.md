# world_dex

Jupyter Notebook 기반의 조류 음성 분류 프로젝트입니다.  
주요 흐름은 학습/실험(`rnn_model.ipynb`)과 GUI 추론(`gui.ipynb`)으로 나뉩니다.

## 프로젝트 구성

- `gui.ipynb`  
	- Tkinter 기반 GUI
	- 오디오 업로드/재생/정지/분류
	- `model_keras.h5` 로드 후 분류 확률 표시
- `rnn_model.ipynb`  
	- 데이터 경로 탐색 및 라벨링
	- 특징 추출(MFCC + zero crossing)
	- Dense 신경망 학습 실험
- `bird_gui/`  
	- GUI 버튼/배경/클래스 이미지 리소스
- `model_keras.h5`, `model_wieghts.weights.h5`  
	- 루트에 있는 모델 아티팩트
- `LICENSE`  
	- MIT License

## 분류 대상 클래스

`rnn_model.ipynb`의 클래스 매핑 기준:

- `Nightingale`
- `Long_tailed_tit`
- `Japanese_Tit`
- `Amaurotis`

## 학습 파이프라인 요약 (`rnn_model.ipynb`)

1. 파일 경로 수집 및 라벨 생성
2. 데이터 분할
	 - `train_test_split(..., test_size=0.2, stratify=y)`
	 - `train_test_split(..., test_size=0.05, stratify=y_train)` (train 내부 validation 분리)
3. 특징 추출
	 - `n_mfcc=40` MFCC 평균
	 - `zero_crossing_rate` 평균
	 - 최종 41차원 벡터
4. 모델 학습(반복 실험)
	 - 입력: `(41,)`
	 - 기본형 예시: `Flatten -> Dense(100) -> Dense(50) -> Dense(4, softmax)`
	 - 실험형: ELU, BatchNormalization 등 조합
	 - 콜백: `ModelCheckpoint`, `EarlyStopping`

## GUI 추론 요약 (`gui.ipynb`)

- 오디오 파일 선택(`filedialog`) 후 `librosa`로 로드
- 동일한 41차원 특징(40 MFCC + zero crossing)으로 변환
- `model.predict(...reshape(1,41))`로 클래스 확률 추론
- Tkinter 화면에 클래스별 결과/확률 바 및 파형 표시

## 실행 방법

### 1) 권장 환경

- Python 3.11 또는 3.12 권장
- `gui.ipynb` 내 안내처럼 Python 3.14에서는 TensorFlow 설치 제약이 있을 수 있음

### 2) 의존성 설치(예시)

```bash
pip install numpy librosa matplotlib pillow opencv-python pygame-ce tensorflow scikit-learn
```

macOS 환경에서 TensorFlow가 기본 패키지로 설치되지 않으면 `tensorflow-macos`를 검토하세요.

### 3) GUI 사용

1. Jupyter에서 `gui.ipynb` 실행
2. 루트 경로에 `model_keras.h5` 존재 확인
3. 오디오 업로드 후 Classify 버튼으로 추론

### 4) 학습 재현

1. Jupyter에서 `rnn_model.ipynb`를 위에서 아래로 순차 실행
2. 데이터 경로/분할/특징 추출/학습 셀을 순서대로 수행

## 주의사항

- 노트북 출력에는 과거 실행 로그(절대경로: `.../LifeDex/...`)가 포함되어 있어, 현재 워크스페이스 기준으로 재실행이 필요합니다.
- `rnn_model.ipynb`는 실험 셀이 매우 많아 동일/유사 블록이 반복됩니다. 재현 시 조류 분류 흐름(4클래스, 41차원 입력) 기준으로 진행하세요.
- 파일명 `model_wieghts...`는 철자 그대로(`wieghts`) 관리되어 있으므로 이름 변경 시 로드 경로를 함께 수정해야 합니다.

## 라이선스

MIT License (`LICENSE` 참고)
