# Functions
### placeholder()
- 변수공간을 잡아두는 함수.
- usage : tf.placeholder( <data type, data shape> )  
    Ex) X = tf.placeholder(np.float32, shape = [ None, 3])  
    => X는 float32타입의 N * 3 크기의 matrix가 들어오는 변수다. 라는 의미 ( 이 때 N은 데이터의 개수를 의미 )

### shape()
- 데이터의 모양을 설정하는 함수. -> in matrix, set size of row and col.
- usage : shape = [ <size1, size2, ... , size n>]  
    Ex) shape = [None, 4] => 몇개의 데이터가 들어올진 모르지만 (None), 4개의 아웃풋(4)이 발생할 것이다. 라는 의미

### Variable()
- 변수를 설정하는 함수.
- usage : tf.Variable(<number info>)  
    Ex) W = tf.Variable(tf.random_normal([1]), name = "weight")

### random_normal()
- 가우시안 분포를 따르며 난수를 생성하는 함수.
- usage : tf.random_normal([<input1, input2, ... , input n>])  
    Ex) tf.random_normal([4, nb_classes])

### reduce_mean()
- 메트릭스에서 각 요소들의 평균을 구하는 함수.
- usage : tf.reduce_mean(<matrix value>)  
    Ex) tf.reduce_mean(tf.square(hypothesis - Y))

### GradientDescentOptimizer()
- Gradient Descent 알고리즘을 활용하여 최적화하는 함수.
- usage : tf.train.GradientDescentOptimizer(learning_rate = <number data> )  
    Ex) tf.train.GradientDescentOptimizer(learning_rate = 0.03)

### Session()
- Session객체를 생성하는 함수.
- usage : tf.Session()<br>
    Ex) sess = tf.Session()

### cast()
- 인자로 전달된 것의 데이터 타입을 재설정해주는 함수.
- usage : tf.cast(<parameter>, <data type>)<br>
    Ex) tf.cast( hypothesis > 0.5, dtype = tf.float32)

### feed_dict()
- placeholder에 값을 할당해주는 함수.
- usage : feed_dict = {<placeholder 1>:<data 1>, <placeholder 2>:<data 2>, ...}<br>
    Ex) feed_dict = {X:x_data, Y:y_data}

### Sigmoid()
- 값을 0 ~ 1 사이의 값으로 변환시켜주는 함수.
- usage : tf.sigmoid(<expression>)<br>
    Ex) tf.sigmoid(tf.matmul(X, W) + b)

### matmul()
- 행렬 곱 연산 함수.
- usage : tf.matmul(<mmtrix variable>, <matrix variable>)<br>
    Ex)tf.matmul(X, W)
<br>
* cross entropy 나온 배경<br>
* sigmoid를 cost function으로 사용할 때 local optimize에 빠질 확률이 높아서 잘 쓰이지 않음 => 시작위치에 따라 값이 다르게 학습됨.

### Cross Entropy (개념적설명)
- Non-negative함. => 항상 값이 0과 1사이의 값으로 표현이 됨. 즉, 결과가 항상 양수이다.
- 때문에 주로 cost function으로 사용.
- usage : tf.nn.softmax_cross_entropy_with_logits(<logits>, <labels>)  
    Ex) -tf.reduce_mean(Y*tf.log(hypothesis) + (1-Y)*tf.log(1-hypothesis)) => 수식을 표현

### minmax-scalar
- Normalized시 주로 사용
- usage : minmax-scalar(<data>)  
    Ex) minmax-scalar(xy)