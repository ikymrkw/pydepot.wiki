## 20文字（10バイト相当）の16進数文字列を生成
```python
 ''.join( random.choice('0123456789abcdef') for _ in range(20) )
```

## 配列やタプルなどのコピーを作りたい
```python
 L2 = L1[:]
 
 # 多次元配列や一般のオブジェクトの場合は、copy.deepcopy を使うと良い
 import copy
 L4 = copy.deepcopy(L3)
```

## 多次元配列の初期化
```python
 M = [[0] * 800] * 600   # これではだめ！　同じリストオブジェクトを参照しているため
 M = [[0 for x in range(800)] for y in range(600)]
 M = [[0] * 800 for y in range(600)]
```

## 例外を積極的に使う
```python
def getName(self):
  try:
    return self._name
  except AttributeError:
    self._name = createName()
    return self._name
```

## 時間を測る
```python
import time
t_start = time.time()
...
t_end = time.time()
print("Elapsed:", t_end - t_start, "sec")  # 小数点以下3桁（ミリ秒）まで測れる

# または

from datetime import datetime
t_start = datetime.utcnow()  # now()でもよい
...
t_end = datetime.utcnow()
print("Elapsed:", (t_end - t_start).total_seconds(), "sec")  # 小数点以下6桁（マイクロ秒）まで測れる
```

## カウンターとヒストグラム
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
