``import numpy as np`` とするのが通例。

NumPy は np.ndarray という型（クラス）で多次元配列（ベクトル、行列、テンソル）を扱う。
Python の sequence 型（リストなど）との主な違いは、要素の型が一様であることと、配列への演算がすべての要素に対して行われること（ブロードキャスト）。

## 配列の生成
基本は、np.array または np.asarray で配列を生成する。
```python
L = [1, 2, 3]
a = np.array(L)
b = np.asarray(L, dtype=np.int32)
```
このように、Pythonのリストなどから nd.array を作るときは、 np.array でも np.asarray でも同じ。
a や b は L とは切り離されているので、 a や b の要素として別の値を代入しても L の要素は変わらない。

```python
a2d = np.array([[1,2,3], [4,5,6], [7,8,9])  # 2次元配列
```

np.array と np.asarray の違いは、引数が ndarray の場合に現れる。
- np.array は新たな配列を作るので、元の配列とは切り離される。
- np.asarray は引数が ndarray （かつ型も合う）なら引数そのものを返すので、実態として同じ配列を指す。
```python
a = np.array([1,2,3])
b, c = np.array(a), np.asarray(a)
print(a, b, c)  # => '[1 2 3] [1 2 3] [1 2 3]'
b[0], c[1] = 8, 9
print(a, b, c)  # => '[1 9 3] [8 2 3] [1 9 3]'
```

0 や 1 のみ、連続値、乱数など特殊な配列を生成することもできる。
```python
# 0や1のみ
np.zeros(dim)
np.zeros( (dim1, dim2) )
np.ones(dim)
np.ones( (dim1, dim2) )

# 連続値
np.arange(stop)           # range() とほぼ同じ
np.linspace(start, stop)  # [start, stop] を 50区間に均等分割する 51個の点を返す

# 乱数
np.random.rand()     # 0～1のランダムな実数を返す
np.random.rand(100)  # 0～1の乱数100個の配列を返す
# 範囲を変えるには、引数で指定するのではなく、ブロードキャストする
rand(10) * 3 + 1     # 1.0～4.0 の 10 次元の配列
# 補足：randn はガウス分布
```

## 配列の結合
```python
# np.r_[...] は要素を結合する。配列を指定してもよいし、要素をそのまま指定してもよい。混じっていてもよい。
np.r_[ np.array([1,2,3]), np.array([7,8,9]) ]  # => array([1,2,3,7,8,9]) 

# np.c_[...] は要素をつないで多次元配列を作る
np.c_[ np.array([1,2,3]), np.array([7,8,9]) ]  # => array([[1,7], [2,8], [3,9]])
```

本当は np.r_['0,0,-1', ...] のように第1引数に文字列で結合規則を書くことができ、np.c_[...] は np.r_['-1,2,0'] と同じ意味になる。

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
## 条件を満たす要素のみから成る配列を作る
```python
# arr[ indexes ] は、各添え字に対応する indexes の要素が True である arr の要素のみからなる配列を返す。
# np.where(arr > 0) は arr の各添え字について対応する要素が > 0 なら 1 を、それ以外なら 0 を入れた配列を返す。
# これらを組み合わせると、条件を満たす部分配列を得ることができる。
arr[ np.where(arr > 0) ]
# 前のarrと後ろのarrは（要素数が同じなら）同じ配列である必要はない。
# たとえば、機械学習の入力データ列 X に対してラベル列 Y が返ってきたとき、
# ラベルが3になったXの要素のみから成る配列は次のように作れる。
X[ np.where( Y==3 ) ]
```
