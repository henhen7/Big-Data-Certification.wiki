# 이상치(outlier) 찾기
## outlier 판정 방법(사분위수 범위)
Q1 - 1.5 * IQR ~ Q3 + 1.5 * IQR을 벗어나는 값을 이상치로 판단
사분위수: 데이터를 크기 순으로 나열한 후 누적 백분율을 4등분한 지점에 해당하는 데이터
Q1 = 25% 지점 , Q2 = Median , Q3 = 75% 지점
IQR = Q3 - Q1

## 예시(Kaggle. T1-1)
```python
# 라이브러리 및 데이터 불러오기
import pandas as pd
import numpy as np
df = pd.read_csv('../input/titanic/train.csv')

# 간단한 탐색적 데이터 분석 (EDA)
print(df.shape)
print(df.isnull().sum())
df.info()
df.head()

# IQR 구하기
Q1 = df['Fare'].quantile(.25)
Q3 = df['Fare'].quantile(.75)

# numpy 활용
Q1_np = np.percentile(df['Fare'], 25)
Q3_np = np.percentile(df['Fare'], 75)

IQR = Q3 - Q1
Q1 - 1.5 * IQR, Q3 + 1.5 * IQR

# 이상치 데이터 구하기
outdata1 = df[df['Fare']<(Q1 - 1.5 * IQR)]
outdata2 = df[df['Fare']>(Q3 + 1.5 * IQR)]
len(outdata1), len(outdata2) # 리스트의 크기 출력

# 이상치 데이터에서 여성 수 구하기, 출력하기 print()
print(sum(outdata2['Sex'] == 'female'))
