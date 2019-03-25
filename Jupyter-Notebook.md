## Notebook の起動ディレクトリを変更するには
起動時のディレクトリを変更するには、まず
    jupyter notebook --generate-config
すると、$HOME/.jupyter/jupyter_notebook_config.py が生成されるので、エディタなどで編集し
    c.NotebookApp.notebook_dir = '/path/to/folder/'
を有効にする。

設定ファイルは Python コードで、上記の値は文字列リテラルなので、Windows でも ``\`` は使わないほうがよい。``/`` で代用可能。

Windows に Anaconda でインストールした場合、 スタートメニューなどのショートカットは引数に $USERPROFILE (?) が
付けてある。するとこのディレクトリで開いてしまうので、引数を消すなどの対応が必要。

## 実行時間を測る
セルの先頭に ``%time`` や ``%%time`` と書くと時間が計測され、表示される。

## Jupyter プロセスを立ち上げずに Notebook (.ipynbファイル) を閲覧する
- Visual Studio Code に VS Code Jupyter Notebook Previewer 拡張機能をインストールする
- NBViewer でブラウザで見る https://github.com/kokes/nbviewer.js
- GitHub にアップロードして見る