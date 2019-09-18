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
