## 標準 logging パッケージ

参考: [Logging HOWTO](https://docs.python.org/ja/3/howto/logging.html)

### 簡単な使い方

```python
import logging
logging.info("Report something")
```

デフォルトではログはコンソールの標準エラー出力に書き出される。

ログのレベルには critical, error, warning, info, debug などがある。

ログメッセージに変数の値などを動的に含めたい場合は、もちろん文字列に変えて渡すこともできるが、文字列化のコストを後回しにする次のような呼び方のほうが望ましい。

```python
logging.error("Failed to load file #%d: %s", file_num, path)
```

### 基礎的な設定変更

ログのレベルは実際には整数だが、よく使うレベルが次のように定義されている： CRITICAL (50), ERROR (40), WARNING (30), INFO (20), DEBUG (10), NOTSET (0)。これらは `logging.INFO` のように変数として定義されおり、上記の `logging.info()` のように簡易出力メソッドが用意されている。

ログをファイルに書き出したり、書き出すレベルを変更したりする基本的な方法は、ログ書き出し前に logging.basicConfig を呼ぶことである。
```python
import logging
logging.basicConfig(filename='myapp.log', level=logging.INFO)
```

basicConfig はログ書き出し前の一度しか有効ではないことに注意。

もっと細かく設定したいときは下記の Logger オブジェクトを使う。

### Logger

実際には Logger というオブジェクトがログ項目の受け取りと書き出しを担っている（その裏側に LogHandler がいる）。上記の `logging.info()` のような簡易メソッドは root ロガーへの書き出しのショートカットである。

```python
import logging
rootLogger = logging.getLogger()
rootLogger.setLevel(logging.WARNING)
```

独自のロガーを用意してもらって使うこともできる。

```python
import logging
logger = logging.getLogger('myapp')
logger.info('Yummy!')
```

## ライブラリ

この記事で紹介されているもの: https://qiita.com/ko-he-8/items/3247e16881cf9ba45c8a
- logzero
- loguru
- pylogrus

APIを簡単にしたり、カラー出力を可能にしたりするのが主。 pylogrus は他の二つとは少し違い、標準の logging の実現クラスを PyLogrus にすることで、 logging を使うアプリケーションを書き換えずに多機能にできる。 
