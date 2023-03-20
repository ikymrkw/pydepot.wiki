Python は、動的型付けを行う、純粋なオブジェクト指向のプログラミング言語。

# 構文
文の終わりは改行で示す。セミコロンで区切って並べてもよい。
あまり意味のあることではないが、Pythonでは式のみでも文にできる。

条件分岐やループ、関数の本体などは複合文（複合ステートメント）として書く。
まず見出し行（ヘッダ）を書き、その後ろにコロン (:) を置いて、その後にブロックを書く。
ブロックは行頭をインデントすることで示す。同じインデントなら同じブロック、インデントが増えたら子ブロック、減ったらブロック終了（endなどは不要）。
```python
if i==0:
    doSomething()

# ブロックが1文のみならそのまま続けて書いてもよい。
for x in list: doAnything(x)
```
ただし、対話モードでは次の行がなくブロックが終わりであることを示すために空行を入力しなければいけないことがある。

コメントは行中のシャープ (#) で開始し、その行の終わりまでコメントになる。

## 行連結

次の2つの方法で、一つの論理行を複数の物理行（改行文字で終わる行）に分けることが可能：
- 行末がバックスラッシュなら次の行と連結される。
- カッコ（丸カッコ、角カッコ、曲カッコ（中カッコ）、および複数行文字列リテラルの引用符三つ）内のトークン間には改行があっても無視されて連結される。

物理行頭のインデントや行末のコメントはあってもよいなくてもよい（無視される）。ただし、複数行文字列リテラル内にはインデントやコメントは入れられない（文字列の内容と解釈される）。

たとえば次のような方法で引数部分を複数行に分けて見やすくしてもよい。
```python
some_func(
    arg1,
    arg2,
    arg3
)
```

## 変数
Python では変数は宣言しなくてもいきなり代入できる。

Python では変数の型（静的型付け）は存在しない。どんな型（オブジェクト）でも代入できる。変数の型は（存在しないので）知ることはできないが、代入されているオブジェクトの型は ``type(obj) is class_info`` や ``isinstance(obj, class_info)`` で参照・チェックできる。

Python には static 変数は存在しない。グローバル変数やクラス変数で代用する。

実は Python では関数は一級オブジェクトであるため、変数名と関数名は区別されていない。 ``def func(...):`` は ``func`` という変数にある関数を結び付ける代入文に過ぎず、``func = lambda ...:`` と書くのと同義である。すでに数値などを代入した変数に関数を代入することもできるし、変数 ``a`` を使って ``a(...)`` と書けば ``a`` を関数だと思って呼び出したことになる。

慣習として、``_`` という変数はダミー変数（書式上変数に代入する必要があるが、実際にはその後参照しない変数）として使われることが多い。for文のインデックス値やタプルへの代入でよく使われる。あくまで慣習なので、言語仕様上 ``_`` が特別扱いされるわけではない。また I18N 用の関数が ``_`` とされることもよくあるので（``_("this is message")`` のように使われる）、識別子の重複を避けるためダミー変数としては ``__`` を使うことも多い。

### スコープ

LGBルール：Pythonインタプリタはある名前が指すものを探すとき、まず関数ローカルのものを探し、なければモジュールグローバルのものを探し、最後に組み込みのものを探す。ブロックローカルという概念はない。Python には（明示的な代入や仮引数以外に）変数の宣言はないため、参照や代入などがプログラム中で使われて初めて変数の存在が認識される（実際には式や文の実行時ではなく、コンパイラやインタプリタが解釈した時点で認識される）。

ただし、グローバル変数へのアクセスは基本的には参照だけが許され、代入はできない。グローバル変数 ``x`` へ代入するには関数の冒頭に ``global x`` と書く。

``global`` と宣言されていない場合、変数への代入が関数内に存在すると、コンパイラはそれを暗黙的にローカル変数と見なす。
この仕様のため、プログラマーはグローバル変数 `x` を参照したつもりで（たとえば ``a = x * 2`` と）書いていても、同じ関数内に `x` への代入が存在すると  `x` は関数スコープ全域でローカル変数と見なされ、上記の参照は代入していないローカル変数を参照しているために UnboundLocalError が発生する。

```python
x = 123  # グローバル変数

def f():
    a = x * 2  # グローバル変数 x を参照するつもりでも UnboundLocalError になる、なぜなら
    ...
    for i in range(20):
        x, y = i, i**2  # ここでローカル変数 x に代入しているため
```


## 式と制御文
```python
if a==0:
    zero()
elif a==1:
    one()
else:
    other()
```

```python
if 0 <= a <= MAX:  # 同じ項を参照する2つの比較演算子は並置できる
    func()
if 0 < f() <= MAX: pass  # 式 f() は一度だけ評価される
if 0 < a > 3: pass       # 奇妙だがこういう並置も可能
```

```python
for x in seq:
    in_loop(x)
    ...
```

```python
for i in range(10):
    in_loop(i)
    ...
```

```python
while x:
    add(x)
    x = next_x()
```

ループには continue と break が書けるほか、else も書ける。
```python
while x:
    if cond1(): continue
    if cond2(): break
    x = next_x()
else:
    ....  # x が偽になってループを抜けるときに実行される。break のときは実行されない。
```

構文上、空のブロックは書けないので、何もしない pass というステートメントがある。
```python
while doSomething(): pass  # doSomething() が False （と解釈される値）を返すまでループ
# または
while doSomething():
    pass
```

with 式 as 変数名: を使うと、ブロックを抜ける際に自動的に close() などが呼ばれる（正確には最初に __enter__() が、最後に __exit__() が呼ばれる）。
```python
with open("abc.txt") as f:
    for line in f:
        print(line.rstrip())
```

# データとオブジェクト
Python ではデータはすべてオブジェクト。

型を知るには ``type(obj)`` とする。``type(obj) is str`` や ``type(obj) in (str, int)`` のようにする。
``isinstance(obj, class_info)`` としてもよい。

オブジェクト固有の識別子（番号）を知るには id(obj) とする。

ビルトイン型は、数値、文字列、リスト、ディクショナリ、タプル、ファイルがある。

None は Java の null に対応。

## 等価性

``obj1 is obj2`` はまったく同じオブジェクトかどうか、``obj1 == obj2`` は意味的に同じかどうかを比較する。
``==`` はリスト同士もdeep 比較できる（リストの要素がそれぞれ ``==`` ならリストも ``==``）。

ビルトイン関数 id(obj) でオブジェクト obj のアドレスを得ることができる。hex(id(obj))とするのが見やすい。

## 真偽値

真偽値は数値で 0 以外なら真、0 なら偽と判断される。
``True`` と ``False`` という名前もあるが、これはそれぞれ 1 と 0 を指す名前に過ぎない。

if 文などのブールコンテクストでは式の値（オブジェクト）が自動的に真偽値に変換される。
- ``None`` は ``False``。
- 数値なら ``0`` のとき ``False``、それ以外は ``True``。
- リスト、タプル、ディクショナリ、文字列などのシーケンスは空のとき ``False``、空でなければ ``True``。
- 一般のオブジェクトは ``len(obj)`` が ``0`` のとき ``False``、らしい。
    - ``obj.__len__()`` が実装されており、整数を返す必要がある。

## 数値
数値は、整数と浮動小数点数がある。＃他にもある？
```python
1        # 整数1
2.0      # 浮動小数点数2.0
int(2.8) # =  2; 丸めは切捨て
int(-2.8)# = -2; 丸めは0方向に切捨て
float(3) # = 3.0
0xAB     # = 171 (16進数, 0Xでも同じ)
0xab     # = 171 (16進数, 0Xでも同じ)
012      # = 10  (8進数)
0o12     # = 10  (8進数, 0Oでも同じ)
0b1111   # = 15  (2進数, 0Bでも同じ)
```

Python 2 では整数同士の割り算が常に整数へ丸められるので、注意が必要。
```python
1/3      # = 0 (切捨て)
2/3      # = 0 (四捨五入ではなく切捨て)
1.0/3.0  # = 0.3333333333333333
1  /3.0  # = 0.3333333333333333
1.0/3    # = 0.3333333333333333
```

Python 3 では整数同士でも自動的に浮動小数点数に変換される。
Python 2 でこの動作をデフォルトにするには、次のようにする。
```python
from __future__ import division
1/3      # 0.3333333333333333
```

数値と文字列表現の間での変換
```python
int('123')       # = 123
int('0xFF', 0)   # = 255 (base==0 ならリテラルと同様に解釈される)
int('11', 16)    # = 17 (明示的にbaseを指定)
                 # このあたりはもしパースできなければ ValueError
str(1+2)         # = '3'
hex(123)         # = '0x7b' (接頭辞0xが付くことに注意)
'%x' % 123       # = '7b'
oct(123)         # = '0173' (接頭辞0が付くことに注意)
'%o' % 123       # = 173
bin(123)         # = '0b1111011'
format(123, 'b') # = '1111011' ("%b"は使えないので注意)
```

## 演算子
複雑な型の話へ行く前に、演算子。
```
 +  加算
 -  減算
 *  乗算
 /  除算
 // 整数除算（x/y 以下の最大の整数；5//2 = 2 だが -5//2 = -3 となる）
 %  剰余
 ** べき乗
  
 ==
 !=
 <
 >
 <=
 >=
 is
 is not
 in
 
 and
 or
 not
 
 &
 |
 ^
 <<
 >>
 ~
 
 x if c else y  3項演算子; CやJavaの c ? x : y に対応
```

## 文字列
→ https://docs.python.org/3/library/stdtypes.html#text-sequence-type-str

文字列リテラルは、基本的には '...' または "..." で書く。' と " の違いはない（Perlと違う）。
```python
 '...'
 "..."
 "Hello %s" % name    # 書式
 r"...\t\m..."        # raw文字列。\がエスケープ接頭辞にならない。正規表現を書くときなどに使う。
                      # ただし引用符のエスケープ(機能抑制)のみ有効："\"" は backslash, double-quote の 2文字になる
 u"日本語"            # Unicode
 u"\u4567"            # Unicode文字のエスケープ
 u"\U12345678"        # Unicode文字のエスケープ
 # ただし、Python 3 では文字列はデフォルトで Unicode なので、u"..." は不要（使えない）。
 "abc" 'def'          # コンパイル時に連結される（実行時に連結するには + 演算子を使う）
```

複数行にまたがるリテラル
```python
 s = "abc"\
     "def"
 s = ("abc"
      "def")
 s = """
 abc
 def
 """        # この場合は改行が含まれる(abcの前、defの後も含まれる)
```

演算
```python
 'abc' + 'def'      # = 'abcdef'
 'abc' * 3          # = 'abcabcabc'
 'cd' in 'abcdef'   # = True
```

文字と数字の変換
```python
 ord('A')   # = 65
 chr(65)    # = 'A'
```

よく使うメソッド
```python
 s.startswith('2011')
 s.endswith('.log')
 s.replace('old', 'new')  # 全部置き換える。正規表現ではない。
 s.split(sep)     # 文字列sepを区切りとして分割したリストを返す "1,,2".split(",") は ("1","","2")
 s.split()        # sepを省略、またはNoneのときは、空白文字の連続で区切る
 s.split(sep, 2)  # 第2引数はmaxsplit（区切り数）。区切る回数なのでmaxsplit+1までのリストを返す。
 s.strip(ws)      # 文字列の先頭と末尾から連続してwsに含まれる文字を除去。省略時は空白文字を除去。
                  # lstripやrstripで片方のみも除去可能
 s.join(seq)      # seqの要素を連結した文字列を作る。sが区切り文字列になる。
```

文字列は不変。文字列は文字のタプルなので、タプルの機能（スライシングなど）も使える。

ビルトイン文字列型のメソッド
https://docs.python.org/3/library/stdtypes.html#string-methods

## コレクション型
文字列も不変シーケンス（コレクション）型のひとつだが、すでに説明したので省略する。

### リスト
リストは配列。任意のオブジェクトを格納できる。すべての要素が同じ型でなくても構わない。
```python
### 初期化
L = [3, 2, 1]
L = []
L = list()
L = [ [1,2,3], [4,5,6], [7,8,9] ]  # 多次元配列
L = [ 'John', 12, [] ]             # 要素の型はなんでもよい

### 参照
L = [1, 2, 3]
L[0]                 # = 1
L[-1]                # = L[len(L)-1] = L[2] = 3
L[1] = 4             # → L = [1, 4, 3]

### スライス [offset1:offset2]
L = [1, 2, 3]
L[1:]                # = [2, 3]  # 1番目以降
L[:2]                # = [1, 2]  # 2番目の前まで
L[1:1]               # = []      # 1番目から1番目の前まで（空）
L[1:2]               # = [2]     # 1番目から2番目の前まで
L[0:2] = [4, 5, 6]   # → L = [4, 5, 6, 3]
L[1:-1]              # = [2]     # 1番目から後ろから1個目の前まで（＝最初と最後を除く）
L[:]                 # L のコピーを作る
L[1::2]              # 1番目からstep 2（1つおき）
L[::-1]              # -1おき = 反転

### 加算・乗算
L = [1, 2] + [3]     # 減算はできないので注意
L * 3                # = [1, 2, 3, 1, 2, 3, 1, 2, 3]
LL = [[0]] * 3       # = [[0], [0], [0]]
LL[0][0] = 1         # = [[1], [1], [1]]  # 同一の配列オブジェクト [0] を参照しているため

### in
for x in L: print x               # イテレータ
if 1 in L: print "L contains 1"   # 所属判定（0 または 1 が返される）

### 主な関数・メソッド
len(L)
L.count(obj)        # obj と == な要素の数を返す
L.index(obj)        # obj と == な（最初の）要素の位置を返す。オプションで開始位置・終了位置を指定できる。
L.append(obj)       # 末尾に obj を追加する
L.insert(index, obj)# index の直前に obj を挿入する
L.extend(iterable)  # 末尾に iterable から得られる要素を追加する
L.pop()             # 末尾の要素を削除し、それを返す。位置を指定することもできる。
L.remove(obj)       # obj と == な（最初の）要素を削除する。何も返さない。要素がなければ ValueError
L.reverse()         # リストは可変なので、L自体が変化する
L.sort()            # 同上
reversed(L)
sorted(L)

zip(L1, L2)        # 二つのリストから、(要素1, 要素2) のペア（タプル）のリストを作る
list(enumerate(L)) # リストから (番号, 要素) のペアを列挙する（list() がそれをリストにしている）

sum(L)       # 合計。Lの要素が数値の場合のみ
```

範囲を指定したリスト生成はリストそのものではできないので、range()関数を使う。
``range([start,] end[, step])``

### タプル

タプルはリストと似ているが、変更できない。
```python
T = ()
T = (1,)             # 要素一つのタプル（コンマがいる）
T = 1,               # 上と同じ
T = tuple()
T = (4, 5, 6)
T[1]       # = 5     # 参照は配列と同様
T = 4, 5, 6          # T = (4, 5, 6) と同じ。タプルを生成するのはカンマ演算子であり、括弧は必須でない。
```

タプルとリストのメソッドはかなり共通している。
タプルのみにあるのは __getnewargs__、
リストのみにあるのは削除系（__delitem__, __delslice__, __pop__, __remove__）と更新系（__iadd__, __imul__, __reversed__, __setitem__, __setslice__, append, extend, insert, reverse, sort）。

### ディクショナリ
ディクショナリは連想配列、ハッシュなどと呼ばれるもの。
```python
D = {}
D = dict()
D = { 'name': 'John', 'age': 12 }
D = dict(name='John', age=12)
D = dict( [ ('name', 'John'), ('age', 12) ] )  # 名前・値ペアのシーケンスから生成

D['name']  # = 'John'  # 参照は配列と同様
D['addr']  # KeyError  # キーがない場合は KeyError
D[1]       # KeyError  # 番号では参照できない
D['name'] = 'Mary'     # 代入
D['city'] = 'New York' # 存在しないキーへも代入可能

list(D)        # = { 'name', 'age', 'city' }   # イテレータとしてはキーのリストを返す
[k for k in D] # 同上
for k in D:
    print "%s: %s" % (k, D[k])

D.has_key(k) # キーがあるか
k in D       # 上と同じ

D.keys()    # キーのリスト
D.values()  # 値のリスト
D.get(key[, default])  # D[key]と同じだが、デフォルト値を与えられる
D.items()   #  (キー, 値) のリスト
D.has_key('name')  # => True

del D['key']  # 要素を削除
D.clear()     # 全要素を削除

# ディクショナリのキーと値を逆にする
map(lambda v,k: (v,k), D.values(), D.keys())  # (v,k) を順に返すイテレータ
# 上記のイテレータを list(...) に入れればリストになるし、
# dict(...) に入れればディクショナリになる。
# （ただし Python 2 では map() はイテレータではなくリストを返すので、list(...) に入れなくてよい。
```

#### 存在しないキーと defaultdict
存在しないキーを参照すると KeyError が起きるが、例外を起こさないために次のような方法がある。
- D.get(key, default) を使う。D[key] += 1 のような使い方はできないので注意。
- __missing__(key) メソッドをオーバーライドする。
- defaultdict(default_factory) を使う。

defaultdictの例：
```python
 from collections import defaultdict
 D = defaultdict(int)
 D[123]      # => 0
 D[456] += 1 # D[456] には 1 がセットされる。
```
default_factory は引数なしの関数で、デフォルト値が必要になったらその戻り値が使われる。上記は int() が 0 を返すので動作する。デフォルト値を 1 にするには defaultdict(1) ではだめで、defaultdict(lambda: 1) とする。

### 集合
set, frozenset: https://docs.python.org/3/library/stdtypes.html#set-types-set-frozenset

```python
s = set()
s.add('abc')
for v in s:
  ...
t = { 'abc', 'def', 'ghi' }  # 集合は値のない辞書ともいえる

# 集合同士の演算
s & t   # s∩t
s | t   # s∪t
s - t   # s - t
```

### リスト内包表記とジェネレータ
リストの初期化ループをリストの定義内に書ける。
```python
L = [ 式 for x in iterable ]
L = [ x*x for x in range(10) ]  # 0..9 のべき乗を要素とするリスト
L = [ x for x in range(10) if x%2==0 ]  # 0..9 のうち偶数だけを要素とするリスト
```

なお map(func, iterable) を使えば、より短く書ける場合がある。

辞書内包表記というのもある
```python
 D = { 式1: 式2 for x in iterable }
```

正確には、[ ] がない「式 for x in list」はジェネレータで、複数の要素が求められる文脈では [ ] なしで書くことができる。
たとえば次のようにしてタプルを作ることができ、両者は同じ結果を返す。
```python
 tuple([x for x in range(10)])
 tuple(x for x in range(10))
```
ただし、処理が異なるため、性能上大きな影響がある場合がある。[ ] があるほうでは、ジェネレータを使っていったんリストを作ってからそれをタプルにしているため、要素数が多いとメモリの量や確保に負荷がかかる。[ ] がないほうでは、ジェネレータから直接タプルを作っている。

ジェネレータの作り方は関数の項を参照。

リスト内包表記専用ではないが、よく組み合わせて使われる関数に all() と any() がある。
all()／any() は、引数のリストのすべての要素／いずれかの要素が True のとき True を返す。
```python
 all(x > 0 for x in nums)
 any(x > 0 for x in nums)
```

# 関数
「def 関数名(引数リスト): 本体」のように定義する。戻り値は return で返す。return はなくてもよい（戻り値のない関数になる）。
```python
 def func(x, y):
     return y + x * 12
```

def 文は宣言ではなく文であることに注意。この文は、実行されると関数オブジェクトを作って名前 func に代入する、一種の代入文と見なすことができる。宣言ではないので、def 文が実行されるまでこの関数は作られないし使うこともできない。

Python は関数も第一級オブジェクトなので、引数や戻り値として受け渡したり、変数に代入したりできる。

Python は動的型付けなので、当然引数や戻り値の型はない。
Python の流儀では、関数は様々な引数オブジェクトの型に広く対応できるように作る。
つまり、名前と引数の数が合うメソッドがあればそれを呼ぶ、というようなダックタイピング的な作り方が推奨されている。

実引数は値渡しである。が、すべての値がオブジェクトなので、Cのように値がコピーされて渡されるのではなく、オブジェクトそのもの（整数なら整数オブジェクト、リストならリストオブジェクト）が渡される。そのため、不変オブジェクトでなければ、値が変更されうる（そういう意味ではCの参照渡しに近い）。
```python
 x = [1, 2, 3]
 func(x)
 # 変数 x そのものが渡されるわけではなく、x が指している [1, 2, 3] というリストオブジェクトが渡される。
 # したがって、変数 x そのものが変化することはないが、[1, 2, 3] が変化することはありうる。
```

## さまざまな引数
```python
 ### 実引数
 f(1, L[0])          # 通常の実引数指定
 f(name=L[0], age=1) # キーワード実引数指定

 ### 仮引数
 # 可変個仮引数
 def f(*pargs)     # タプルに格納
 def f(**kargs)    # ディクショナリに格納（キーワード引数のみで呼び出し可能）
 
 def f(x='', y=1) # デフォルト値付き
```

引数の形式は混在可能だが、順序制約がある。
- 実引数では、キーワード引数のあとには他の引数を指定できない。
- 仮引数では、通常、*、** の順で指定しなければならない。
 def f(a, *pargs, **kargs): print a, pargs, kargs

実引数での * や **：
```python
 x = [7, 8, 9]
 f(1, 2, *x, 3, 4)  # f(1, 2, 7, 8, 9, 3, 4) と同じ
 # *identifier は identifier をイテレータとみなして引数列に展開する。
 # 仮引数は pargs でなくても構わない。
 y = { 'name': 'John', 'age': 25 }
 g(**y)  # g(name='John', age=24) と同じ
 # **identifier は identifier をマップとみなしてキーワード引数列に展開する。
 # 対応する kwargs がなければならない。
```

## ジェネレータ
return でなく yield を使うと、ジェネレータを返す関数を作ることができる。

```python
 def f(s):
     i = 0
     while i<len(s):
         yield s[i]
         i += 1
```

この関数は generator オブジェクトを返す。
generator は値が要求されるたびに yield で出力された値を返すが、関数実行途中の状態を憶えている。
呼び出し側が generator に値を要求すると、関数は yield 後の状態から処理を再開する。
関数から抜けると、それ以上値はないという意味になる。

使う側は次のようにする。
```python
 L1 = list(f('abcde'))
 L2 = [x for x in f('ABCDEFG')]  # [f('ABCDEFG')] ではジェネレータ1個のリストになるのでダメ
 for x in f('foobar'): ...
```

## lambda 式
```python
 lambda arg1, arg2, ..., argN: 式
```
- lambda は無名関数を作るもの。つまり def のように名前へ代入することなしに関数オブジェクトだけを作る。
- lambda 式は式（def のように文ではない）。
- lambda の関数本体も式で、return しなくても式の結果が返される。

## 主な高階関数
```python
 map(func, seq)    # seq の各要素に関数 func を適用した戻り値の列を新たなリストにして返す
 map(func, seq1, seq2, ...)  # seq1, seq2, ... の要素が func の引数になる
 
 # func として None を渡すと何もせず引数をリストとして返す func とみなされる。したがって：
 # [Only for Python 2]
 map(None, dic.values(), dic.keys())  # キーと値を入れ替えたリストのリストを返す
 # [For Python 3] 3 では「map()はmap objectを返すだけ」「func==Noneでは動作しない」ため次のようにする
 [ (v,k) for v,k in map(lambda v,k: (v,k), d.values(), d.keys()) ]
 [ list(map(lambda v,k: (v,k), d.values(), d.keys())) ]
 [ *map(lambda v,k: (v,k), d.values(), d.keys()) ]
```

## ビルトイン関数
```python
 len(seq)
 cmp(x, y)    # => bool
 str(obj)     # ユーザに見せる文字列にする
 repr(obj)    # デバッグ用の文字列にする（eval(repr(obj))で戻せるように"classname(arg1,arg2,kw1=arg3"などとする）
              # 数値や文字列は repr すればリテラルとしてエスケープされるので、argのところはreprして出力すればよい
 range(5)     # => [0, 1, 2, 3, 4]
 range(3,5)   # => [3, 4]
 range(1,8,2) # => [1, 3, 5, 7]
 sorted(sequence)
 reverse(sequence)
 
 all(iter)    # => boolean
 any(iter)    # => boolean
 map(func, iter1, iter2, ...)  # iterが出す値を引数として func を呼び、その戻り値を要素とするリスト（イテレータ）を作る
 zip(L1, L2)  # => (L1の要素, L2の要素) という 2-tuple を順に返すイテレータ
              # L1, L2, ... は正確にはイテレータであれば何でもよい。
              # zipは最短のイテレータで止まる。長いイテレータも参照するには itertools.zip_longest を使う。
 zip([1,2,3], [7,8,9])        # => [(1,7), (2,8), (3,9)] ※
 zip(*zip([1,2,3], [7,8,9]))  # => [(1,2,3), (7,8,9)] ※
 enumerate(iter[, start])  # iterを (連番, iterの要素) というタプルのリスト（イテレータ）にする
 for i, name in enumerate(name):
     print i, name

 # ※ map や zip は Python 2 では list を返すが、Python 3では map object, zip object という
 #    イテレータを返す。リストにするには list(zip(...)) または [*zip(...)] とする必要がある。
 #    また map/zip object はいったんイテレートされてしまうと値を出力しなくなるので、
 #    変数に代入して何度も参照するような使い方はすべきでない。

 # リフレクション
 type(obj)                 # => ???
 isinstance(object, cls)   # => bool

 # アトリビュート関連
 hasattr(obj, name)        # => bool
 getattr(obj, name)        # => object
 setattr(obj, name, value)
```

## アトリビュート
```python
 getattr(obj, name)
 setattr(obj, name, value)
 hasattr(obj, name)
```

# クラス
```python
 class Node:
     クラス本体
 
 class Node2(Node): pass   # 継承
 class Node3(Node, Node2): pass # 多重継承（ダイアモンド継承も許される）
```

## メンバー（メソッドと変数）

メソッドは第1引数で自身のインスタンスを受け取る（名前を self とするのが慣例）。
自身の属性を参照するときは self.attr_name とする必要がある。
自動解決はしてくれないので注意。
```python
 class X:
     def hoge(self):
         self.id = "HogeHoge"
```

初期化メソッド（コンストラクタ）は ``__init__`` という名前で定義する。
```python
 class Node4:
     def __init__(self, arg):  # 引数はなくてもよい
         初期化本体
 
 class Node5(Node4):
     def __init__(self, arg):
         super(Node5, self).__init__(arg)  # 親クラスの初期化を使う場合
```

変数はクラス変数とインスタンス変数に分けられる。
```python
class A:
    x = 1  # クラス変数
A.x  # = 1

class B:
    def __init__(self):
        self.y = 2  # インスタンス変数
b = B()
b.y  # = 2

class C:
    z = 3  # クラス変数
    def __init__(self):
        self.w = 4  # インスタンス変数
C.z  # = 3
c = C()
c.w  # = 4

# クラス変数はインスタンス変数のデフォルト値としても振舞う。
# インスタンス変数に代入してもクラス変数の値は変わらない。
c.z  # = 3  # インスタンス変数を参照（デフォルト値＝クラス変数）
c.z = 5     # インスタンス変数に代入
c.z  # = 5  # インスタンス変数の値は変わっている
C.z  # = 3  # クラス変数の値は変わっていない
```

クラスメソッドは第1引数にクラスを受け取る。スタティックメソッドは受け取らない。
```python
 class name:
     class_var = "hoge"
     
     @classmethod
     def fclass(cls):
         cls.class_var = ...
     
     @staticmethod
     def fstatic():
         ...
```

``__name`` のように ``__`` で始まる名前のメンバーは隠蔽され、クラス外部からはアクセスできない（下記の例外あり）。

``__name__`` 形式をもつ名前のメンバーメソッドは、他のよく知られた操作の別名として使われている。これらの特殊なメソッドは上記の ``__`` による隠蔽の効果を受けない（？？？どうやって実現されている？？？）。

```python
 x.__contains__(y)          == y in x
 x.__format__(spec)         == 
 x.__eq__(y)                == x==y
 x.__ne__(y)                == x != y
 x.__ge__(y)                == x >= y
 x.__gt__(y)                == x > y
 x.__le__(y)                == x <= y
 x.__lt__(y)                == x < y
 x.__add__(y)               == x + y
 x.__mul__(y)               == x * y
 x.__mod__(y)               == x % y
 x.__rmul__(y)              == y * x
 x.__rmod__(y)              == y % x
 x.__getattribute__('name') == x.name
 x.__getitem__('name')      == x[name]
 x.__getslice__(i,j)        == x[i:j]
 x.__hash__()               == hash(x)
 x.__len__()                == len(x)
 x.__str__()                == str(x)
 x.__repr__()               == repr(x)
 x.__sizeof__()             == 
 
 x.__new__(args)            == x(args)
 x.__getnewargs__           == x(args) に与えることができる引数型のリスト
```

# 例外
## 例外の構文
try/except/finally が Java の try/catch/finally に相当。
いずれも見出しとして書く（except の後には例外の型を書く）。
```python
 try:
     somethingThatMayRaiseException
 except SomeException:
     doWhenRaised
 finally:
     doRegardlessExceptionRaisedOrNot
```

複数の例外をキャッチすることも可能:
```python
 except (FileNotFoundError, TypeError) :
     print('ファイルが開けませんでした')
```

raise が Java の throw に相当、assert は条件付き raise。
```python
raise name
raise name, data  # Python 2 の仕様。Python 3 では使えない。
raise exception   # Python 3 の仕様
raise exception from cause_ex  # Python 3 の仕様
raise             # 直近に発生した例外を再度上げる
```

名前のない except を書いた場合、
sys.exc_type と sys.exc_value により例外の名前とデータを得ることができる。

except ... as ... とすることで、例外オブジェクトを指定した識別子に代入することも可能。
```python
 except SomeError as e
```
ただし、この識別子は except 節を抜ける際に削除されるので、節の外では参照できないことに注意。

受けた例外オブジェクトからデータを取る：
```python
 except ZeroDivisionError as e:
     print("type:{0}".format(type(e)))
     print("args:{0}".format(e.args))
     print("message:{0}".format(e.message))
     print("{0}".format(e))
```

## 例外オブジェクト

Python 3 では、例外は BaseException の（サブクラスの）インスタンスでなければならない。
`raise` の後に書く式は例外クラス、または例外インスタンスでなければらなない。

プログラマーが自身で raise する例外はおよそ次のようなもの（のサブクラス）だろう
- Exception
- TypeError
- ValueError
- RuntimeError, NotImplementedError

既存のメソッドをオーバーライドしたり（たとえば dict など）、並列プログラミングをしたりするならもう少し多くの例外が視野に入るだろう。

以下は古い Python 2 の仕様：

例外オブジェクトには文字列例外とクラス例外がある。

文字列例外は文字通り文字列を例外として発生させる。文字列例外は is でマッチングされるため、まったく同じインスタンスを指していなければならない。

クラス例外は任意のクラスを例外として発生させる。クラス例外は except で指定したクラスまたはサブクラスかどうかでマッチングされる。

ビルトイン例外はクラス例外。Exception, StandardError, ArithmeticError, OverflowError などいろいろ。
ユーザが作る例外は Exception のサブクラスにするべき。

クラス例外における例外オブジェクトはインスタンスではなくクラスであることに注意。raise instance は raise instance.__class__, instance と同じ。

## アサーション
```python
 assert test式, data
```

この assert 文は次の条件付 raise と同じ。
```python
 if __debug__:
     if not test式:
         raise AssertionError, data
```
ただし、__debug__ は -O フラグがなければ 1 になるビルトイン名。

```python
   # 変数 word が文字列型かどうか調べる
   assert isinstance(word, basestring), "variable 'word' is not string"
```

assertはデバッグモードでないと無視されるので注意。
