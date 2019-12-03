https://docs.python.org/ja/3/library/unittest.html

基本
```python
import unittest

class TestHoge(unittest.TestCase):
    def test_foo(self):
        expected = 10
        actual = hoge.foo(2, 3)
        self.assertEqual(expected, actual)

if __name__ == "__main__":
    unittest.main()
```

上記のコードがファイル ``test_bar.py`` に保存されているなら、``python test_bar.py``で実行できる。

またモジュールとして ``python -m unittest test_bar`` と実行することもできる
（この場合 ``main`` を実行する部分は不要）。