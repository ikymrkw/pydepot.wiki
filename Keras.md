## モデルの定義と構築
```python
from keras.models import Sequential

model = Sequential()
model.add(Dense(...))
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