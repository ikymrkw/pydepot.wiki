# 例外とアサーション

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
