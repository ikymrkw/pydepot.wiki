``import numpy as np`` とするのが通例。

## 配列の生成
```python
np.array(iterable)
np.zeros(num)
np.zeros( (num1, num2) )
np.ones(num)
np.ones( (num1, num2) )

```python
# np.r_[...] は要素を結合する。配列を指定してもよいし、要素をそのまま指定してもよい。混じっていてもよい。
np.r_[ np.array([1,2,3]), np.array([7,8,9]) ]  # => array([1,2,3,7,8,9]) 

# np.c_[...] は要素をつないで多次元配列を作る
np.c_[ np.array([1,2,3]), np.array([7,8,9]) ]  # => array([[1,7], [2,8], [3,9]])
```

本当は np.r_['0,0,-1', ...] のように第1引数に文字列で結合規則を書くことができ、np.c_[...] は np.r_['-1,2,0'] と同じ意味になる。

np.linspace(start, stop)

## 乱数配列の生成
```python
np.random.rand()  # 0～1の値を返す
np.random.rand(100)  # 0～1の値100個の配列を返す
```

## ヒストグラムと数え上げ
```python
hist, bins = np.histogram(arr)
```
histはi番目の区間(bin)の個数の配列（n次元）、binsはi番目の区間の始点=i+1番目の区間の終点の配列（n+1次元）

```python
np.histogram(arr, bins=100)  # 100区間(bin)に分ける。デフォルトは10。
np.histogram(arr, range=(1.0, 6.0))  # binsの範囲。デフォルトは(arr.min(), arr.max())
np.histogram(arr, density=True)  # hist を個数の配列でなく濃度の配列にする（合計が1.0になるように正規化される）
```

離散値・カテゴリカルデータを数え上げるだけであれば、unique()でよい。
```python
np.unique(arr, return_counts=True)
# (arr1, arr2) が返る。arr1はユニークな値のリスト、arr2はarr1の各要素の登場回数。
```
