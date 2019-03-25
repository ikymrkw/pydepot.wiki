[[Natural Language Toolkit]]

## pycrypto
ハッシュ関数は標準ライブラリにあるが、暗号アルゴリズムや暗号学的に安全な乱数生成器はないので、
pycrypto をインストールする必要がある。

ただし、Python 3.6 以降は標準ライブラリ secrets が追加され、そこで安全な乱数生成ができるらしい。

### インストール

    pip install pycrypto

pycrypto は C のソースコードを含み、pipでのインストール時にコンパイルする必要がある。
Linux なら問題ないが、Windows には通常 Cコンパイラが付いていないのでエラーでも止まる。
が、エラーメッセージに書いてあるように、Microsoftから専用のCコンパイラが無料配布されているので、
これをダウンロードしてインストールしておく必要がある。

### 乱数生成

注意：Python 3.6 以降では、標準の secrets でも同じことが可能。

```python
 # 疑似ファイルI/Oでの任意長バイト列の生成
 from Crypto import Random
 rng = Random.new()
 key = rng.read(16)  # 出力はバイト文字列
 
 # その他の乱数
 from Crypto.Random import random
 random.choice( ('apple', 'banana') )
 random.getrandbits( k )   # kビットの long integer を返す
 random.randint(0, 255)    # 0 <= N <= 255 の整数を返す
 random.randrange(...)     # 引数は range と同じで、その範囲の要素を1つ選んで返す
 random.sample(population, k)
 random.shuffle(seq)
```

### AES

```python
 from Crypto import AES
 key = ...
 iv = ...
 cipher = AES.new(key, AES.MODE_CBC, iv)
 encrypted = cipher.encrypt(b'plaintext here!!')
 decrypted = cipher.decrypt(encrypted)
```

鍵、IV、平文、暗号文などの入出力はすべてバイト文字列。

このメソッドではパディングは一切行われないので、別途する必要がある。

暗号文に IV は含まれないので、別途保存・送信する必要がある（ただし MODE_OPENPGP のときに限り OpenPGP の仕様に従い IV が追加される、らしい）。
