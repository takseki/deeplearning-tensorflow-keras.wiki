## 1.1 偏微分
* 合成関数の微分, 連鎖律（chain-rule）
  * 1変数の場合 (1.18)式
  * 多変数の場合 (1.27)式

## 1.2 線形代数
* 要素積の記法 (1.50)式
> 一般的ではないと思うが、本書では多用されているっぽい。

## 2.1 Python2とPython3
本書ではPython3を使う。

## 2.2 Anaconda
* Windows : Anacondaインストーラ
* Mac, Linux : pyenv経由でのAnacondaインストールが推奨されている

## 2.3 Pythonの基本
* ブール型は数値型のサブタイプ (True : 1, False : 0)
> 以下のようなBool計算が後で出てくる。  
> 1 + True  
> True * False

## 2.4 NumPy
* ドット積
  * 行ベクトルと列ベクトルの区別がない。b^t A は dot(b, A) で良い。
* スライス
* ブロードキャスト
  * newaxis : 次元を追加する
例) ベクトルの直積

## 2.5 ディープラーニング向けライブラリ
3章以降のコードを動かすには、TensorFlowとKerasをインストールする必要がある。
### 2.5.1 TensorFlow
2015年11月にGoogleがオープンソース化。

### 2.5.2 Keras
* TensorFlow（やTheano） のラッパー。
* 設定ファイル `~/.keras/keras.json` でバックエンドを指定できる。

### 2.5.3 (参考) Theano
* 自動微分
  * 導関数を明示的に与えなくて良い
> たぶんTensorFlowでも使われている
