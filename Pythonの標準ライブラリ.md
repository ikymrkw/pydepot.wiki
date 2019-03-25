# 実行環境 (sys)
```python
sys.stdin  # 標準入力ストリーム
sys.stdout  # 標準出力ストリーム
sys.stderr  # 標準エラー出力ストリーム
```

## コマンドライン引数
```python
 import sys
 argvs = sys.argv  # 引数リスト
 # 引数リストには python コマンドの引数が格納される。
 # 0にスクリプト名、1、2、……に引数。
 #
 # 細かく言うと：
 # - python abc.py x y z と実行した場合、
 #   argvs[0] == "abc.py", argvs[1] == "x", ... となる。
 # - Unix-like OS で shell bang を使い、./abc.py x y z と実行した場合、
 #   argvs[0] == "./abc.py", argvs[1] == "x", ... となる。
```

argparseモジュールを使うともっといろいろできる。
```
 import argparse
 
 parser = argparse.ArgumentParser()
 parser.add_argument("infile", type=file)
 parser.add_argument("--foo")
 args = parser.parse_args()
 lines = read_lines(args.infile)
```

## 終了
```python
 sys.exit(exitcode)
```

プログラムの終了時に関数を呼びたいときは、atexitモジュールを使う（かつては sys.exitfunc だったが、2.4以降では deprecated）。Ctrl-Cで終了された場合も呼ばれる。
```python
 import time
 import atexit
 
 def finisher():
     print "Finished!"
 
 atexit.register(finisher)
 
 while True:
     print "waiting..."
     time.sleep(1)
```

# サブプロセス
コマンドの実行結果（標準出力、エラー出力）を受け取る。
```python
 import subprocess
 p = subprocess.Popen(['cmd', 'arg1', 'arg2'], stdout=subprocess.PIPE, stderr=subprocess.PIPE)
 (s_stdout, s_stderr) = p.communicate()
 if p.returncode==0:
     print s_stdout
```

p.communicate() はサブプロセスが終了するまで待機する。

p.communicate() 時の標準入力・出力・エラー出力はデフォルトでは Python のプロセスのものが使われる。
したがって、出力は python を実行したシェルに出力されたりする。出力したくない場合は、上記のように PIPE に接続する。入力も同様で、PIPE につなげば communicate(input) の引数が入力に使われる（文字列型？）

# ファイル操作
## ビルトイン

```python
 f = open('foo.txt', 'r')
 data = f.read()
```
なお、モードを 'rU' とすることで改行文字の違いを無視できる。'rb' ならバイト読み出し。

1行ずつ読み込み
```python
 for line in f: ...
 for line in f.readlines(): ...  # in f と同じ？
 for line in sys.stdin: ...  # 標準入力の場合
```

## osモジュール
```python
 chdir('path')
 getcwd()
 remove('path')
 rename('before', 'after')
 mkdir('path'[, 'mode']) 
 mkdirs('path'[, 'mode'])
 rmdir('path')
 removedirs('path')
 listdir('path')
 walk('path'[, topdown=True][, onerror=None])  # ジェネレータを返す。
     # 要素は (ディレクトリ名, 子ディレクトリのリスト, ファイルのリスト) の三つ組（タプル）。
```

# 乱数
random モジュールに含まれる。
```python
 randint(a, b)       # a <= x <= b のランダムな整数 x を返す
 uniform(a, b)       # randint と同様だが、実数を返す
 random()            # 0以上1以下の実数を返す
 randrange(start, end, step)  # range と同様だが、ランダムに並べ替えたシーケンスを返す
 choice(シーケンス)  # シーケンスからランダムに選んだ一つを返す
 shuffle(シーケンス, 関数)  # シーケンス自身をシャッフルする。関数は省略可だが、random()同様の乱数関数を指定する。
 sample(シーケンス, n) # シーケンスからn個選んで返す。同じ要素は重複して選ばない。
 seed(x)             # シードする。xは省略可。randomモジュールが読まれた時点で呼ばれている。
```

ただし、これらは暗号学的安全ではない。必要なら PyCrypto モジュールの Crypto.Random を使う（後述）。

# 文字符号化
文字列同士でよければ str.encode/decode メソッドでできる。
```python
 'ABC'.encode('hex')     # = '414243'
 '414243'.decode('hex')  # = 'ABC'
 # hex 以外に utf-8 や base64 なども可能。
 
 # codecs.encode(s, encoding) や .decode(s, encoding) でもOK
```
ストリームを使いたい場合は codecs パッケージを使う。

```python
 codecs.getreader("UTF-8")(sys.stdin)   # ストリームからUTF-8で読み込む
 codecs.open("filename", "r", "UTF-8")  # ファイルからUTF-8で読み込むためのファイルストリームを生成
```

なお、Python 3 では文字列（文字ストリーム）とバイト列（バイトストリーム）は厳密に区別されるようになったため、文字ストリームを返す sys.stdin をデコードすることはできない。sys.stdin.detach() とするとバイトストリームを得られるので、こちらを使うと良い。

# Base64 と uuencode
```python
 'abc'.encode('base64')
 'abc'.encode('uu')
```

# 正規表現
re パッケージを使う。[https://docs.python.org/3/library/re.html#module-re]
```python
 import re
 
 m = re.match("re", input)
 if m:
     print m.group(1)
 m = re.search("re", input)
 pattern = re.compile("re")
 re.split(',', 'abc,def,ghe')  # = ('abc', 'def', 'ghi')
```

# copy
```python
 copy.copy(obj)      shallow copy
 copy.deepcopy(obj)  deep copy
```

# 双方向キュー (deque)
http://docs.python.jp/2.5/lib/deque-objects.html

```python
 from collections import deque
 q = deque()   # or deque(iterable)
 first = q[0]  # リストと同様のアクセスも可能
 tail = q.pop()
 head = q.popleft()
 q.append(x)
 q.appendleft(y)
 q.extend(iterable)
 q.extendleft(iterable)
```

ただし、q[1:2]のようなスライスはできない模様。

# 時間
UNIX時刻（epochからの秒数）を得るには
```python
 import time
 
 time.time()
 => 1445241301.727  # UTCの秒数（浮動小数点）で実質的にミリ秒までわかる。
 time.ctime()
 => 'Mon Oct 19 16:58:38'   # ローカル時間の文字列
```

次の方法でも可能（datetimeはマイクロ秒までわかる）。
```python
 import calendar
 from datetime import datetime
 
 unixtime = calendar.timegm(datetime.utcnow().timetuple())
 => 1427868082
```

逆にUNIX時刻からdatetimeを得るには、datetime.utcfromtimestamp(int) を使う。
```python
 from datetime import datetime
 datetime.utcfromtimestamp(142786082)
 => datetime.datetime(2015, 4, 1, 6, 1, 22)
```

UTC時間のままでは to_str や print してもUTCの時間が表示される。タイムゾーンを変える必要がある。
```python
 import pytz
 from datetime import datetime
 d = datetime.utcnow()
 pytz.utc.localize(d).astimezone(pytz.timezone('Asia/Tokyo'))
 => datetime.datetime(2015, 7, 10 19, 10 20, 740000, tzinfo=<DstTzInfo 'Asia/Tokyo' JST+9:00:00 STD>)
```

差分を取るには、time.time()を引き算してもよいが、datetimeなら差分オブジェクトになる。
```python
 from datetime import datetime
 x = datetime.utcnow()  # now()でもよい
 ...
 y = datetime.utcnow()
 d = y - x   # d は timedelta オブジェクト(日, 秒, マイクロ秒のみ保存されている)
 d.days            # 日部分
 d.seconds         # 秒部分
 d.microseconds    # マイクロ秒部分
 d.total_seconds() # 日・秒・マイクロ秒を秒換算した浮動小数点数を返す
```

sleep するには
```python
 import time
 time.sleep(1.5) # 単位は秒
```

# マルチスレッド (threading)

```python
 import threading
 
 def main():
     worker = threading.Thread(target = f, args = ("abc", ))
     worker.start()
 
 def f(msg):
     while True:
         print msg
         time.sleep(1)
```

Thread生成時に daemon を指定できるが、いきなり止まるので推奨されない。
Eventなどを使って適切に処理すべき。
```python
 ev = threading.Event()
 ev.is_set()
 ev.set()
 ev.clear()
```

# シリアライゼーション (Pickle)
Pickle はシリアライゼーションのためのモジュール。
```python
 obj = range(100)
 from cPickle import dump
 output = open('obj.pkl', 'wb')
 dump(obj, output, -1)
 output.close()

 from cPickle import load
 input = open('obj.pkl', 'rb')
 obj = load(input)
 input.close()
```

# 各種データの入出力
## CSV
読み込み
```python
 import csv
 f = open("abc.csv", "rb")
 for row in csv.reader(f):
     print row  # row は文字列のリスト
```

## XML
xml.etree.ElementTree を使う。[http://docs.python.jp/2/library/xml.etree.elementtree.html]

```python
import xml.etree.ElementTree as ET
tree = ET.parse('filepath')
root = tree.getroot()

root.find('.//customer')  # XPathサブセットで要素を指定
```

名前空間については、名前空間のマップを指定して検索することができるらしいが、
robinに入っていたETでは未対応だった。この場合、"{namespaceuri}tagname" というように
中括弧で囲って名前空間URIを書くしかないらしい。

## JSON
```python
 import json
 
 text = json.dumps(data)
 text = json.dumps(data, indent=4, sort_keys=True)
 # data は、基本は Python のリスト／タプルまたはディクショナリだが、
 # 文字列を渡すと JSON エンコードしてくれる。
 # dumps のフォーマッティングには jinja2 が必要かもしれない。
 
 data = json.loads(jsontext)
```

# カウンターとヒストグラム
```python
 class Counter(dict):
     def __missing__(self, key):
         return 0
     def add(self, key):
         """Add count for the key. If key is None, it is ignored."""
         if key!=None: self[key] += 1
     def histogram(self, desc=False):
         """Returns a new list of (v, k)-tuples sorted by v (then k)."""
         result = map(None, self.values(), self.keys())
         result.sort(None, None, desc)
         return result
 
 c = Counter()
 c.add('Jan')
 c['Feb'] += 1
 for k in c: print (k, c[k])
 for (v, k) in c.histogram():
     print "%3d: %s" % (v, k)
```

もっとまじめにやりたければ pandas （[https://qiita.com/ysdyt/items/9ccca82fc5b504e7913a 参考]）を使うとよい。

# メッセージダイジェスト (hashlib)
```python
 import hashlib
 hashlib.md5('abc').hexdigest()  # 16進文字列を返す。他に sha1(), sha256() など。
```

# バイト列 (bytearray)
Python 2 では文字列はバイト列なので、文字列として扱うこともできるが、要素は文字(列)なので整数として扱うのが少々不便（chrやordを入れないといけないので）。

bytearray は 0～255 の int の配列として使える。ほぼ文字列と同様のメソッドが利用可能。

```python
 # 生成
 bytearray()
 bytearray([1, 2, 3, 255])
 bytearray.fromhex('abcd')
 
 # 参照
 bb[1]
 bb[1:3]
 
 # 結合
 bb1 + bb2
 bb1 * 4
 
 # 文字列化
 ''.join(["%02x" % b for b in bb])   # 16進数表現。hex()は使えない。
 str(bb)                             # バイト文字列
```
