型ヒントはオプション機能で、書かなくてもよいが、頑健でわかりやすいコードを書くためにはできるだけ使った方がよい。

型ヒントは静的・動的にチェック・強制されるわけではない。
プログラマーがコードそのものや doccomment を見て参考にするほか、
`mypy` などのツールや Visual Studio Code などの IDE が利用して型の不一致チェックや適切な補完を行う。

# 基本

最初に代入する際に、変数名の直後に `: 型` という形式で記載する。
```python
name: str
age: int = 25
```

関数の場合は `-> 型` という形式で記載する。仮引数にも変数と同様に型ヒントを付けられる。
```python
def f() -> str:
    return "dummy"
def g(a: int, b: int = 123) -> int:
    return a + b
```

型はユーザ定義のクラスでも構わない。

# コンテナ型（ジェネリクス）

`list`, `tuple`, `dict` のように、中に他の値を格納する（あるいはもっと一般的に、特定の型の値を扱う）クラスを指定するとき、単に `list` だけ指定してもあまり意味がない。
```python
def f(names: list):
    s: str = ''
    for n in names:
        s += n  # この n の型は何？？？
```

そこで、コンテナ型の扱う型を記載する方法が用意されている。
```python
def f(names: list[str]):
   n = names[0]  # n の型は str
```
```
list[str]       # 全要素が str の list, 長さは自由
list[str, str]  # 全要素が str で長さが 2 の list
tuple[str]      # str 要素1つだけの tuple
tuple[str, ...] # 任意長の tuple
dict[str, int]  # str -> int の dict
```

＃ 以上は Python 3.9 以降の話 (PEP-0585)。Python 3.8 以前では typing モジュールを使う。

```python
from typing import List, Tuple, Dict

def f(names: List[str]):
   n = names[0]  # n の型は str
```
```
List[str]       # 全要素が str の list, 長さは自由
List[str, str]  # 全要素が str で長さが 2 の list
Tuple[str]      # str 要素1つだけの tuple
Tuple[str, ...] # 任意長の tuple
Dict[str, int]  # str -> int の dict
```

あるいは `from __future__ import annotations` を書けば 3.9 以降の書き方が使えるようになる。
