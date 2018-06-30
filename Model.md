각 모델에 대한 특징을 정리한 문서입니다.
------------
1. Linear Regression
    - 세상에 있는 많은 데이터, 현상들이 연속적인 것이 많이 있음.
    - 값을 예측할 때, 종속 변수와 연관된 독립변수 간의 관계를 정량화 할 때 주로 사용.
    - 데이터가 주어지면, 그 데이터에 잘 맞는 Linear한 선을 찾는 작업. => 학습
    - Score를 예측하는 모델에서 주로 사용.

* linear regression으로 classification시 발생하는 문제
    1. 학습을 할 때마다 기준이 달라진다.
    2. 평균보다 매우 큰 데이터에의해 모델이 망가질 수 있다.
=> 이를 극복하고자 Sigmoid함수를 찾게 되었고, Logistic classification등장.

2. Logistic classification
    - Score 예측이 아닌 분류를 목적으로하는 예측모델에서 주로 사용.
    - 주로 2가지를 분류할 때 사용.

* Multinomial classification
    - 여러개의 Binary Logistic으로 구현가능. 각각의 classifier 가 존재해야함 -> 매우 복잡. -> 하나의 classifier를 통해 분류가 가능. 이것이 softmax
    - matrix 곱연산을 통해 단순화를 이룸.

3. Softmax classification
    - n개의 값을(Score)입력하면 n개의 확률값(0~1사이 값, sum = 1)을 반환. (Softmax function)
    - 이것을 갖고 데이터를 분류하는 모델