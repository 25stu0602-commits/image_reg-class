# image_reg-class
# 🧠 Image Classification vs Image Regression

컴퓨터 비전(Computer Vision)에서 **이미지 분류(Classification)** 와  
**이미지 회귀(Regression)** 는 모두 이미지를 입력으로 하지만,  
출력의 성격이 전혀 다릅니다.

---

## 📊 개념 요약 도표

| 구분 | 🖼️ **Image Classification** | 📏 **Image Regression** |
|------|------------------------------|--------------------------|
| **출력 형태** | 범주형(Class Label) | 연속형(Numerical Value) |
| **출력 예시** | `고양이`, `강아지`, `자동차` | `나이 23.7`, `온도 18.5°C`, `거리 2.1m` |
| **예측 목표** | 이미지가 **무엇인지 분류** | 이미지에서 **수치적 값 추정** |
| **출력층(Activation)** | `Softmax`, `Sigmoid` | `Linear` |
| **손실 함수 (Loss)** | Cross Entropy Loss | Mean Squared Error (MSE) |
| **평가 지표 (Metric)** | Accuracy, F1-Score | RMSE, MAE, R² Score |
| **활용 예시** | 얼굴 인식, 품목 분류, 질병 판별 | 나이 예측, 밝기 측정, 거리 계산 |
| **출력 예시 시각화** | ![분류 예시](https://upload.wikimedia.org/wikipedia/commons/2/2c/Neural_network_classification_diagram.png) | ![회귀 예시](https://upload.wikimedia.org/wikipedia/commons/3/3a/Linear_regression_diagram.svg) |

---

## 🧩 작동 구조 비교

| 단계 | Image Classification | Image Regression |
|------|----------------------|------------------|
| **입력** | 이미지 입력 (예: 고양이 사진) | 이미지 입력 (예: 사람 얼굴 사진) |
| **신경망 처리** | CNN 등으로 특징 추출 → 클래스 확률 예측 | CNN 등으로 특징 추출 → 실수 값 출력 |
| **출력 결과** | `Cat: 0.95, Dog: 0.03, Car: 0.02` | `Age = 23.4` |
| **결과 해석** | 확률이 가장 높은 클래스를 선택 | 예측된 숫자 자체가 결과 |

---

## ⚙️ 코드 비교 (Keras 예시)

| Classification | Regression |
|----------------|-------------|
| ```python<br>model.add(Dense(3, activation='softmax'))<br>model.compile(loss='categorical_crossentropy', metrics=['accuracy'])<br>``` | ```python<br>model.add(Dense(1, activation='linear'))<br>model.compile(loss='mse', metrics=['mae'])<br>``` |

---

## 🧭 핵심 요약

| 구분 | 설명 |
|------|------|
| Classification | 이미지를 **여러 범주 중 하나로 분류**하는 문제 |
| Regression | 이미지를 통해 **연속적인 수치값을 예측**하는 문제 |
| 핵심 차이 | 출력의 형태(Class vs Number)와 손실 함수의 차이 |

---

## 📚 참고 자료
- TensorFlow Docs: [https://www.tensorflow.org/tutorials](https://www.tensorflow.org/tutorials)  
- PyTorch Tutorials: [https://pytorch.org/tutorials](https://pytorch.org/tutorials)  
- OpenCV + AI 응용 예시: 얼굴 분류(Classification) vs 나이 예측(Regression)

---

*Made for GitHub README by a high school learner exploring AI & OpenCV 🧩*
`````````````````````
