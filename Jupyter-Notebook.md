- Jupyter Documentation: https://jupyter.readthedocs.io/en/latest/

## IPython の機能とマジックコマンド
`式` とすると式の結果が表示される。表示されるのは結果オブジェクトをreprしたもの。

`obj?` とするとオブジェクトの情報が表示される。

`obj??` とするともっと詳細な情報が表示される。

`!cmd` とするとシステム上でコマンドを実行できる。

`%command` とするとマジックコマンドとして解釈される。マジックコマンドの一覧や仕様は [IPythonのページ](https://ipython.readthedocs.io/en/stable/interactive/magics.html) に書いてある（IPythonが提供する機能）。

### matplotlib
``%matplotlib inline`` と書くと、プロット画像が画面に表示される。

``plt.show()`` を実行した時点で出力されるが、実行しなくてもセルの最後では自動的に出力される。

### 実行時間を測る
``%time <code>`` とすると、codeの実行にかかった時間が表示される。

セルの先頭に ``%%time`` と書くと、そのセル全体の実行時間が計測され、表示される。

### 割り当てられている変数を表示する
``%who`` で変数のリストを表示する。

``%whos`` とすると、変数の型や値も表示する。

## 可視化

### HTML を表示
```python
from IPython.display import HTML
HTML("""<a href='http://www.example.com/'>Link</a>""")
```

[ipywidgets](https://ipywidgets.readthedocs.io/en/latest/) を使うとボタンなどのウィジェットを容易に配置できる。

## 設定、外部
### Notebook の起動ディレクトリを変更する

起動時のディレクトリを変更するには、まず
```shell
jupyter notebook --generate-config
```
すると、$HOME/.jupyter/jupyter_notebook_config.py が生成されるので、エディタなどで編集し
```
c.NotebookApp.notebook_dir = '/path/to/folder/'
```
を有効にする。

設定ファイルは Python コードで、上記の値は文字列リテラルなので、Windows でも `\` は使わないほうがよい。`/` で代用可能。

Windows に Anaconda でインストールした場合、 スタートメニューなどのショートカットは引数に `$USERPROFILE` (?) が
付けてある。するとこのディレクトリで開いてしまうので、引数を消すなどの対応が必要。

### ブラウザ制御

ブラウザを勝手に（ローカルで）起動したくない場合、 `--no-browser` を付ける。（設定ファイルの場合は？）

起動するWebブラウザを変えるには、Windowsの場合、設定ファイル jupyter_notebook_config.py に次のように書く。
```python
import webbrowser
webbrowser.register('chrome', None, webbrowser.GenericBrowser("C:/Program Files (x86)/Google/Chrome/Application/chrome.exe"))
c.NotebookApp.browser = 'chrome'
```

### 他ホストからアクセスする
サーバとしてリスンする IP アドレスを `0.0.0.0` または `'*'` とする。（こうするとすべてのインタフェースをリスンしてしまうので、それを防ぎたい場合は特定の IP アドレスを指定する。）

コマンドライン引数なら `--ip=0.0.0.0`、設定ファイル (jupyter_notebook_config.py) なら `c.NotebookApp.ip = 0.0.0.0` とする。

なお、大抵は `--no-browser` を付けたほうがうれしいだろう（ブラウザを自動で起動しない）。

### Jupyter プロセスを立ち上げずに Notebook (.ipynbファイル) を閲覧する
次のような方法がある。
- Visual Studio Code に VS Code Jupyter Notebook Previewer 拡張機能をインストールする
- NBViewer を介してブラウザで見る https://github.com/kokes/nbviewer.js
- GitHub / GitHub Enterprise / GitLab にアップロードして見る

ターミナルで見るには次のようにするとよい。
```shell
jupyter nbconvert --stdout --to markdown pytorch.ipynb  # | less
```

### Jupyter Notebook 内で補完を行う
`conda install -y -c conda-forge jupyter_contrib_nbextensions` して再起動。タブで候補が出る。

https://qiita.com/SaitoTsutomu/items/1326e05eb992a8aa849d