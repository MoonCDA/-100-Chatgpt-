# -100-Chatgpt-# Titanic Survival Prediction

## 프로젝트 소개
이 프로젝트는 **타이타닉 생존자 예측**을 목표로 합니다.  
주어진 승객 정보를 바탕으로 머신러닝 모델을 학습하고, 테스트 데이터의 생존 여부를 예측합니다.

## 사용한 데이터
- **train.csv**: 학습용 데이터, 생존 여부 포함  
- **test.csv**: 테스트용 데이터, 생존 여부 없음  
- 컬럼 예시: `PassengerId, Pclass, Name, Sex, Age, SibSp, Parch, Ticket, Fare, Cabin, Embarked`

## 데이터 전처리
1. **결측치 처리**  
   - `Age`, `Fare` → 중앙값으로 채움  
   - `Embarked` → 최빈값으로 채움  
2. **범주형 데이터 수치화**  
   - `Sex`: male → 0, female → 1  
   - `Embarked`: C → 0, Q → 1, S → 2  
3. **Name에서 Title 추출**하여 새로운 feature 생성  
4. 필요 없는 컬럼 제거: `Name`, `Ticket`, `Cabin`  

## 모델
- **Random Forest Classifier** 사용
- 하이퍼파라미터 조정 없이 기본값으로 학습
- 검증 정확도: 약 0.815

## 결과
- 테스트 데이터에 모델 적용 후 submission 파일 생성
- Kaggle 제출 결과: 약 0.74 정확도
- 모델 개선 아이디어:
  - Feature Engineering 강화  
  - 다른 모델(XGBoost, LightGBM 등) 적용

## 사용법
1. 필요한 라이브러리 설치
```bash
pip install pandas scikit-learn numpy
