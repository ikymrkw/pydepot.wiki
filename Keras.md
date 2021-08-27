## モデルの定義と構築
```python
from tensorflow import keras

model = keras.Sequential()
model.add(keras.layers.Dense(...))
...
# または keras.Sequential([keras.layers.Dense(...), ...]) とする
model.compile(...)

# モデル構造の表示
model.summary()
```

## 訓練
``model.fit(...)`` とか ``model.train_on_batch(...)`` とかを使う。

## 学習済みパラメーター（重み）の保存と読み出し
```python
model.save_weights('filename.h5')
model.load_weights('filename.h5')
```

## 推論
```python
y = model.predict(...)
```

## 中間層の出力を得る
```python
from keras.utils.layer_utils import K

get_1st_layer_output = K.function([model.layers[0].input], [model.layers[0].output])
layer_output = get_1st_layer_output([x,])
```

## 勾配を得る
```python
# Backend = TensorFlow の場合
import keras.backend as K
grads = K.gradients(model.output, model.input)  # model.output[:, label] あるラベルの出力だけならこうする
sess = K.get_session()
e_grads = sess.run(grads[0], feed_dict={model.input: np.array([x])})
```

## GPUを使わない
```python
# TensorFlowの場合
import keras
import tensorflow as tf
import keras.backend as K

K.tensorflow_backend.set_session(tf.Session(config=tf.ConfigProto(device_count = {'GPU': 0})))
```
