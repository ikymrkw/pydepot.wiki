http://pandas.pydata.org/pandas-docs/stable/

## 基本的なデータ型
```Series``` は 1次元データで、1つの軸にインデックス（数値やラベル）が付いている。

```DataFrame``` は 2次元データで、2つの軸にそれぞれインデックス（数値やラベル）が付いている。

詳しくは[こちら](https://github.com/ikymrkw/pydepot/blob/master/pandas.ipynb)。

## 使い方
```import pandas as pd``` とインポートするのが慣例。

```python
import pandas as pd
```

バージョン確認は ```print("version =", pd.__version__)```

### DataFrameの生成
```python
# 2次元リストの場合、行ラベルと列ラベルが自動で振られた行列になる
arr = [ [1,2,3,4], [5,6,7,8], [9,10,11,12] ]
df = pd.DataFrame(arr)
df.shape  # = (3, 4)
df.index   # = RangeIndex(start=0, stop=3, step=1)
df.columns # = RangeIndex(start=0, stop=4, step=1)
# 列0,1,2,3、行0,1,2 の 3x4行列

# 辞書のリストの場合、行ラベルは数値が自動で振られ、列ラベルは辞書のキーになる
D = [ { 'name': 'John', 'age': 12 }, { 'name': 'Mary', 'age': 9 } ]
df = pd.DataFrame(D)
df.shape  # = (2, 2)
df.index   # = RangeIndex(start=0, stop=2, step=1)
df.columns # = Index(['age', 'name'], dtype='object')

# （属性：属性値リスト）の辞書からも生成できる
df = DataFrame({ 'name': ['alice', 'bob'], 'age': [12, 9] })

# JSONからデータフレームへ変換
pd.read_json(JSONSTRING)
pd.read_json(FILENAME)
pd.read_json(FILENAME, lines=True)  # 1行が1JSONのテキスト

# 補足：
# PandasはPythonコード上で1行ずつ追加していくような生成には向いていない。
# リストのリストを作ってからDataFrameにするか、CSVファイルなどに書いて
# 読み込むほうがよい。
```

### インデックス
DataFrame は必ずインデックスをもつ。インデックスは各行を一意に特定できる（特別な）列のこと。

デフォルトでは DataFrame は各行に自動で自然数のインデックスをつける。

特定の列をインデックスにしたい場合は、set_index()で後から指定する。
CSVから読み込む場合は生成時に指定可能（DataFrame()で生成する場合はおすすめしない）。
```python
 # 後から指定
 df = df.set_index('userid')
 # 生成時
 df = pd.read_csv('abc.csv', index_col='userid')
```

指定したインデックスを忘れて、デフォルトに戻す（自然数の自動採番にする）こともできる。
```python
 df = df.reset_index()
 # ただし、元のインデックスも別の列として保持したまま、新しいインデックスが作られる。
 # 元のインデックスを取り除きたい場合は drop=True を引数に加える。
```

インデックス（特に自動採番されたインデックス）に名前を付けるには：
```python
 df.index.name = 'rowid'
 # 保存時だけでよければ、保存メソッドにも命名機能がある
 df.to_csv('abc.csv', index_label='row_id')
```

### 基本操作

#### 内容確認
```python
# 外形確認
df.shape     # => (rows, cols)
df.index     # 行ラベルのリストまたはRangeIndex
df.columns   # 列ラベルのリストまたはRangeIndex
df.head()
df.tail()
df.describe()  # 各列の平均などの統計値
df.corr()      # 列間の相関

# 列間の相関を可視化
plt.matshow(df.corr())
plt.colorbar()
plt.show()

# 列間の関係を散布図で表示
_ = pd.plotting.scatter_matrix(df, figsize=(15, 15))

# 列間の関係をペアプロット
sns.pairplot(df, hue='{label_col_name}')

# 入っている値のリスト
df['eventid'].unique()  # => array

# 欠損値チェック
df.isna().sum()  # { 列: 欠損値の数 } の Series を返す
```

#### 参照
``df[slice]`` や ``df.loc[slice]``, ``df.loc[slice, slice]`` が使える。
これらはラベルで参照し、結果が1次元なら```Series```を、2次元なら```DataFrame```を返す。
（```df.loc[slice, slice]``` で値が1個になったらその値そのものを返す。）

```df[slice]``` は列ラベルを slice で参照し、インデックスと指定された列のみから成るデータを返す。
列ラベルが数値や時刻の場合は、```df[1]```, ```df[1:3]``` などが使える。
列ラベルが文字列の場合は、```df['name']``` など。
```df[:]``` はどちらの場合も使える。

```df[expr]``` は条件式を書ける。
```df[df.name == 'John']``` とか ```df[df.age > 10]``` とか。
これは該当行のみ（列はすべて）から成る```DataFrame```を返す。

```df.loc[slice]``` は行ラベルを slice で参照し、データを返す。
```df.loc[label, label]``` は行、列の順で参照し、該当するデータを返す。

for文でループしたいときは、iterrows() を使うのがよい。
```python
for index, row in iterrows():
    no = row['No']
    ...
```

```python 
# 検索
df2 = df.query('eventid="cowrie.login.success" or eventid="cowrie.login.failed"')
```

#### セルの操作
```python
# NaNしかない列を削除（非破壊的）
df3 = df2.dropna(how='all', axis=1)
# axis=0なら列を消す
# how='any' ならひとつでも NaN の列を消す

df4 = df.set_index('session')  # => DataFrame
# index を 'session' にした DataFrame を返す

protos = [ df4.loc[sess_id, 'protocol'] for sess_id in df3['session'] ]
df3['protocol'] = protos  # df3にprotocol列を追加（または更新）

# 行の追加
# インデックスがわかっている場合（インデックス 15 で、15の行がない場合）
df.loc[15] = 0  # すべての列が 0 の行
df.loc[15] = [0, 1, 2]
# インデックスを自動採番で付けたいときは次のようにする
s = pd.Series( [0, 1, 2], index=df.columns )
df = df.append( s, ignore_index=True )  # append は新しい DataFrame を返すだけなことに注意
# 補足：
# PandasはPythonコード上で1行ずつ追加していくような生成には向いていない。
# リストのリストを作ってからDataFrameにするか、CSVファイルなどに書いて
# 読み込むほうがよい。

# DataFrameの結合（行方向の結合）
df1 = pd.DataFrame(...)
df2 = pd.DataFrame(...)
df = pd.concat([df1, df2])
df = pd.concat([df1, df2], sort=True)  # Pandasの後方互換性のため、付けないと警告が出る
df = pd.concat([df1, df2], ignore_index=True)  # indexが重複している場合、無視して付け直す

# 行の削除
df2 = df.drop(行インデックスのリスト)
df2 = df.drop(df[df.age > 17].index)  # ある列の値を条件にして該当する行を削除

# 列の削除
df2 = df[df.columns.drop('col1')]
df3 = df[df.columns.drop(('col2', 'col3'))]
```

### 登場数を数え上げる
Series.value_counts() で数えることができる。デフォルトでは多い順にソートされる。
```python
vcounts = df['username'].value_counts()
```
value_counts() の戻り値は登場数の Series で、元の値が index になっている。

### ソート
```python
dfs = df.sort_values()
dfs = df.sort_values(ascending=True)  # 昇順/降順を指定
dfs = df.sort_values('name')
dfs = df.sort_values(['name', 'age'])
dfs = df.sort_values(['name', 'age'], ascending=[True, False])
dfs = dfs.reset_index(drop=True)  # インデックスを振り直し、元のインデックスは捨てる
```

### 欠損値とNaN

NaN は ``numpy.nan`` で表現される。

NaN かどうかのチェックは ``numpy.isnan(v)`` を使う。
``v == numpy.nan`` としてはいけない（``numpy.nan==numpy.nan``は``False``になる）。
``numpy.isnan(None)`` もできない（TypeError が raise される）ので注意。

TODO: dropna() とか fillna() とか。

### 配列・リストを取り出す

NumPy配列 (ndarray) または PandasArray への変換
```python
df['name'].to_numpy()           # => ndarray
df['name'].to_numpy(copy=True)  # => ndarray (複製)
df['name'].array                # => PandasArray

df['name'].values  # Pandasではvaluesもあるが、現在は非推奨
```

PythonのListにするには、ndarray.tolist() を使う。
```python
df['name'].to_numpy().tolist()
df['name'].values.tolist()  # 古いPandasの場合
```

### データの保存
他で再利用するなら csv や json などの形式が便利。
```python
df.to_csv()  # 複数行の文字列を返す
df.to_csv('xyz.csv')  # ファイルに書き出す
# デフォルトでは index=True なので（自動的に付けられたものも含む）行インデックスも（空列名で）書きだされる。
# 不要な場合は index=False をつける
df.to_csv(index=False)
```

効率や速度を重視するなら hdf や pickle が良い。
```python
df1.to_hdf('mydata.h5', 'main')
df2.to_hdf('mydata.h5', 'sub')   # 第2引数はkeyで、1つのファイルに複数のテーブルを保存できる

df3 = pd.read_hdf('mydata.h5', 'main')
# complib='blosc' を付けると圧縮される（他のアルゴリズムでもよい）。大きいデータは圧縮したほうが速い。
```

## カテゴリー変数

列をカテゴリー変数と見なすには
```python
df[colname] = df[colname].astype('category')
```

`'category'` という型があるわけではないので、カテゴリー型を見たいときは次のようにする。
```python
pd.api.types.is_categorical_dtype(df[colname])  # => bool

# カテゴリー型の列だけを見る
df.select_dtypes(include='category')  # => DataFrame (view)
```
