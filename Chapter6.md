## 6.1 Bidirectional RNN

* static_bidirectional_rnn の説明 https://www.tensorflow.org/api_docs/python/tf/nn/static_bidirectional_rnn
* static_bidirectional_rnn の実装 https://github.com/tensorflow/tensorflow/blob/r1.6/tensorflow/python/ops/rnn.py

単方向の RNN は5章では自前実装だったが、staic_rnnというのがある。
これは"セル"（=隠れ層?）に対応している。

static_rnn を2つ (forward, backward) 並べたのが static_bidirectional_rnn と思ってよい。
backward は単に入力を時間について逆順にして cell に入れて、出力の順序を再び入れ替えている。

outputs[-1] とすることで、h(T)の値が得られる。h(T)は前向きのセルの値と後ろ向きのセルの値を並べたもの
h(T) = [h_f(T) h_b(T)]^T

出力層は softmax(hW + b) となる。

本来は outputs[t] を出力層に作用させて、時刻 t の予測値が
* 過去からの影響（前向きセル）
* 未来からの影響（後ろ向きセル）  

を含んだものとして得られるのが Bidirectional RNN。

この本は画像の分類に最後の時刻の値だけ使っていて、本当に意味があるのか謎。

## 6.2 Encoder-Decoder

* Encoder-Decoder による機械翻訳サンプルの説明 https://www.tensorflow.org/tutorials/seq2seq
