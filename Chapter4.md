## 4.3
### 活性化関数
* tanh
* ReLU
* Leaky ReLU
* Parametric ReLU

### ドロップアウト
ドロップアウトはミニバッチ単位で乱数を振り直してマスクする枝を決める。
学習時の重み係数Wは、予測時には全体に(1-p)倍する。

## 4.5
### 正規化
`X = X - X.mean(axis=1).reshape(len(X), 1)`
axis=1で良いのか?

### 学習率の設定
#### モメンタム
勾配降下法は等速運動で、モメンタムは加速度項をいれたもの。

#### Nesterovモメンタム

#### Adagrad

#### Adadelta

#### RMSprop

#### Adam

### Early Stopping
一定のエポック数を通して、ずっと誤差が増えていたら学習を打ち切る

### Batch Normalization
入力データに対して正規化するのではなく各層の線形和と活性化関数の間に正規化処理が挟まっている
`h=f(BN(Wx))`

Batch Normalizationを入れる場合、入力データに対しての正規化はしていない


