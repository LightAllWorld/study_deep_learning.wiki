* Logistic (Sigmoid)

* GradientDescent
  - cost함수가 convex 형태를 띄웠을 때 최적의 값을 찾아가는 알고리즘.
  - 이 때 최적의 값을 얻기위해 미분을 사용 (편미분)
  - running rate라는 개념이 존재하는데 이 것은 값을 이동시키는 것.

* Cross Entropy
  - 예측이 틀렸을 경우, 패널티를 주어 학습을 제대로된 방향으로 나아가게 함.
  - 여러개의 training set이 있을 경우 전체의 개수로 나눠서 평균을 구함.
  - 주로 Cost함수에 많이 이용됨.

* Softmax
  - Score가 들어오면 Probability로 변환해주는 것

* One-hot Encoding
  - 1개만 활성화 해주는 함수.
  - 0과 1을 가지고 표현.

* Normalization
  - 입력 데이터간의 차이가 심할 경우 제대로 학습이 되지 않음. 따라서 이 경우 정규화를 통해서 차이를 줄여야함.
  - 주로 사용 되는 것중 하나는 minmax-scalar가 있음 
 