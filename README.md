# Titanic 생존자 예측 프로젝트
- **Dataset**: [Kaggle Titanic - Machine Learning from Disaster](https://www.kaggle.com/competitions/titanic/overview)
- **Project Goal**: Pclass와 생존자(Survived) 간의 관계를 분석하고, 이를 통해 생존 여부를 예측하는 모델을 개발
- **Used Algorithms**: Logistic Regression, Random Forest
- **Feature Engineering**:
  - Age: 결측값을 중간값으로 대체하여 왜곡을 줄임
  - Cabin: 결측치를 새로운 카테고리로 치환
  - Embarked: 결측치를 최빈값으로 대체하여 정보 손실 최소화, 이후 레이블 인코딩 적용
  - Fare: 하나를 중간값으로 대체, MinMaxScaler를 사용해 표준화된 수치로 변환
  - Sex: 범주형 변수를 One-Hot Encoding 적용해 인코딩
  - Target과 관련이 없는 특성을 Drop 처리해 특성 간결화
- **During**: 2025-08-05 ~ 2025-08-06

- **Goal**
  - 랜덤 포레스트를 이용해 각 컬럼 간의 상관 관계 분석을 통해 생존 여부를 결정짓는 유의미한 특성을 찾고, 이를 기반으로 차원 축소 후 생존자를 예측한다.
  - 이후 로지스틱 회귀를 통한 생존 여부 예측 모델과 랜덤 포레스트를 활용한 예측 모델을 차원 축소 여부를 기준으로 비교한다.
- **목차**
  1. EDA
  2. 데이터 전처리, 상관 분석
  3. 로지스틱 회귀 분석
  4. 랜덤 포레스트 분석
  5. 모델 비교 및 결론
  6. 소감
