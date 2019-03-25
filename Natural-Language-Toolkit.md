http://nltk.org/

Python 2 系でないとうまく動かない。

まずは ``import nltk`` を実行。

``nltk.download()`` により、GUI でコーパスやモジュールのダウンロードができる。

ただし、HTTPプロクシの背後で動かすには ``nltk.set_proxy('http://proxy:port')`` とする。認証付きのときは ``set_proxy('...' ('user', 'pass'))``。

## テキストの読み込み
URLから
```python
 from urllib import urlopen
 url = "http://www.gutenberg.org/files/2554/2554.txt"
 raw = urlopen(url).read()
```
プロクシを通すには urlopen を次のようにする。
```python
 proxies = {'http': 'http://proxy:port'}
 raw = urlopen(url, proxies=proxies).read()
```

ファイルから
```python
 f = open('document.txt')
 raw = f.read()
```

これではデフォルトのエンコーディング (sys.getdefaultencoding()) になってしまうが、エンコーディングを指定して読み込むには次のようにする。
```python
 import codecs
 f = codecs.open('sometext.txt', 'r', 'utf-8')
```

ファイルから（EUC-JPで）
```python
 dataset = PlaintextCorpusReader("/path/to/dir/", r'filename.txt', encoding='euc-jp')
```
``r'filename.txt'`` のところは ``'regex'`` にしてもよい。

ただし、日本語としてのトークナイズをしたければ、もっとほかのオプションを追加する必要がある。

文字ストリーム (html) がHTMLのとき、マークアップを除去するには
```python
 raw = nltk.clean_html(html)
```

## 基本的な操作
### トークン化
```python
 tokens = nltk.word_tokenize(raw)
 tokens = nltk.wordpunct_tokenize(raw)  # 記号を語の一部にしない
 tokens = nltk.line_tokenize(raw)
 tokens = nltk.blankline_tokenize(raw)
 tokens = nltk.sent_tokenize(raw)
 tokens = nltk.regexp_tokenize(raw)
 tokens = nltk.sexpr_tokenize(raw)
 tokens = nltk.tokenize(raw)
```

### Text
Text化
```python
 text = nltk.Text(tokens)
```

Text はそもそも単語の列（シーケンス、iterable）。
```python
 text[0]  => 'The'
```

Textに対する操作
```python
 text.collocations()        共在する単語列のリストを表示する
 text.concordance('word')   word の出現文脈を表示する
 text.similar('word')       word と似た文脈で使われている単語を表示する
```

### 語の正規化
ステミングとは、語から接辞を取り除く。
```python
 porter = nltk.PorterStemmer()
 lancaster = nltk.LancasterStemmer()
 newword = porter.stem(word)
 # 変化部が除去されて変な語になるので注意：everything -> everyth など
```

レマタイズとは、見出し語化である。
```python
 from nltk.stem import WordNetLemmatizer
 lmtzr = WordNetLemmatizer()
 lmtzr.lemmatize('dogs')  # returns 'dog'
```

### 頻度分布
```python
 fd = nltk.FreqDist("abracadabra")  # 文字列はシーケンスの例として与えている
 fd.tabulate()
    a    b    r    c    d
    5    2    2    1    1
 fd.keys()      => ['a', 'b', 'r', 'c', 'd'] 
 fd.freq('a')   => 0.45454545454545453  # = 5/11
```

### Nグラム
```python
 for w1,w2,w3 in nltk.trigrams(words):
     print "%s/%s/%s" % (w1, w2, w3)
```

## 関連ライブラリ
視覚化
- Matplotlib
- NetworkX

2数値計算（行列、線形代数）
- NumPy

## クラスタリング
help(nltk.cluster) を見るべし。

## アプリケーション
help(nltk.app)

```python
    chartparser:  Chart Parser
    chunkparser:  Regular-Expression Chunk Parser
    collocations: Find collocations in text
    concordance:  Part-of-speech concordancer
    nemo:         Finding (and Replacing) Nemo regular expression tool
    rdparser:     Recursive Descent Parser
    srparser:     Shift-Reduce Parser
    wordnet:      WordNet Browser
```

## コーパスの利用
nltk.corpus の下に、コーパスを扱うための機能（Readerなど）と主要なコーパスデータが格納されている。
```python
 from nltk.corpus import gutenberg
 gutenberg.fileids()  => リスト
 text = nltk.Text(gutenberg.words('austen-emma.txt'))
 # gutenberg.raw(fileid)
 # gutenberg.words(fileid)
 # gutenberg.sents(fileid)
```

- gutenberg --- グーテンベルグ・プロジェクトのテキストのごく一部
- webtext --- Webのテキスト、チャットなど
- nps_chat --- IMチャット
- brown --- ブラウンコーパス。ジャンル分けされた 500 のテキスト。
- reuters --- ロイターのニュース文書。分類付き。
- inaugural --- 米大統領就任演説

http://nltk.googlecode.com/svn/trunk/nltk_data/index.xml

コーパスの基本的な機能
- fileids()
- fileids([categories])
- categories()
- categories([fileids])
- raw()
- raw(fileids=[f1,f2,f3])
- raw(categories=[c1,c2])
- words()
- words(fileids=[f1,f2,f3])
- words(categories=[c1,c2])
- sents()
- sents(fileids=[f1,f2,f3])
- sents(categories=[c1,c2])
- abspath(fileid)
- encoding(fileid)
- open(fileid)
- root()
- readme()

自分で用意したテキストをコーパスとして扱うには、用意されている Reader を使う。
```python
 mycorpus = nltk.corpus.PlaintextCorpusReader('/base/dir/', '.*')
```

nltk.book には NLTK本のためのデータが格納されている。from nltk.book import * でロードされる。
