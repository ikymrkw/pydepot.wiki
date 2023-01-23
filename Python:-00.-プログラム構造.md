ソースコードは .py という拡張子のファイルに書くのが通例。

ソースコードの冒頭に、そのソースコードを符号化している文字エンコーディングを書くことができる。
```python
 # -*- coding: utf-8 -*-
```

標準的なスタイルでは、インデントはスペース4つで構成される。インデントにタブ文字を使ってはいけない。

## ドキュメンテーション文字列

関数やクラスなどの最初に書かれた文字列は、プログラムの実行上は意味がないが、ドキュメンテーション文字列として使われる。help(obj) により表示される。
```python
 def func(x, y):
     """Calculates some value from x and y."""
     return x + y
 
 help(func)
```

## モジュール
モジュールは1個の *.py ファイルに相当する。import文で py ファイルを読み込み、実行し、現在のモジュールのスコープに別のスコープの名前を取り込むことができる。

mod1.py というファイルがあったとする。
```python
 import os
 ...
 def func_a(...): ...
 def func_b(...): ...
```

これをインポートして使えるようにするには、以下のようにする。
```python
 # モジュールをインポート
 import mod1
 mod1.func_a(...)
 
 # モジュール内の特定のメンバーのみをインポート
 from mod1 import func_b
 func_b(...)
 
 # モジュール内の全メンバーをインポート
 from mod1 import *
 func_a(...), func_b(...)
 
 # 名前を変えてインポート
 import mod1 as mmm
 mmm.func_a(...)
 
 from mod1 import func_b as bbb
 bbb(...)
```

読み込む側から見ると、読み込むモジュール名（たとえば上記の mod1 など）は変数名にすぎない。ただの変数なので、代入文などで上書きすることが可能。

読み込まれる側（モジュール側）では、pyファイルのトップレベルインデントの文の列が実行されることになる。定義・代入された変数（関数も変数の一種）は読み込む側ではモジュール名の変数が指すオブジェクトの要素として追加される。モジュール内での import も代入の一種なので、モジュール外の変数・名前には影響を与えない。

トップレベルインデントだがモジュールとして読み込まれるときには実行されたくない文は、次のように記述する。
```python
 if __name__ == '__main__':
     # ここに記述、たとえば
     print "Hello World!"
```
これはpyファイルを直接実行したときのみ実行されるので、モジュールのテストコードなどを書くのに使われる。

## パッケージ
複数のモジュールを集めたものをパッケージと呼ぶ。パッケージは、ファイル構成上はディレクトリに該当する。パッケージとして扱いたいディレクトリには ``__init__.py`` を配置する必要がある。

たとえば次のようなファイル配置のとき
```
abcd/
abcd/__init__.py
abcd/xyz.py
test.py
```

test.py には次のいずれかを書くことができる（同時に書いてもいいが、わかりにくいし、あまり意味はない）。
```python
# ケース1
import abcd.xyz
abcd.xyz.func()

# ケース2
from abcd import xyz
xyz.func()

# ケース3
from abcd.xyz import func
func()
```

またいずれも ``as nnn`` を加えて短いまたは別の名前でインポートしても構わない。

### __init__.py

``abcd`` はモジュールではないので、そのままではメンバーを持てない。つまり
```python
import abcd
abcd.xyz.func()     # これはできない（abcd.xyz が存在しない）
```
のように、``abcd.xyz`` という参照はできない（``import``文でのみ可能）。

ただし、``__init__.py`` 内でメンバーを持たせることができる。
```python
# __init__.py において:
import abcd.xyz as xyz  # 相対パスではないことに注意
from abcd.xyz import func
NNN = 999

# test.py において:
import abcd
abcd.xyz.func()
abcd.func()
abcd.NNN
```

Star import ``from abcd import *`` を許容するには、 ``__init__.py`` に次のように書く。
```python
# __init__.py:
__all__ = ["xyz"]
```
``*`` の対象は指定したモジュールだけなので、ディレクトリ内の余計なモジュールまでロードされてしまうことを防げる。ただし、モジュールをアクセス不能にできるわけではなく、 ``from abcd import secret_module.py`` のように指定すればロードできる。
