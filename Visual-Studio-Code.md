手軽に機械学習環境を作るには virtualenv (venv) + VSCode が良い。

- 事前準備
    - VSCode をインストールし、Python拡張機能を入れておく。
    - Python (3) をインストールし、 pip で venv をインストールする。
- 作業の開始
    - 作業フォルダを作り、そこでコマンドプロンプトを起動して `py -m venv .ml` を実行（`.ml` はフォルダ名かつ環境名なのでわかれば何でもよい）。
    - VSCode を開いて、「フォルダを開く...」でそのフォルダを開く。2回目からは「最近使用した項目を開く」でいい。
    - そのままだと venv 環境が有効になっていないかもしれないので、左下の「`Python 3.x.y 64-bit`」というところをクリックして「`Python 3.x.y 64-bit ('.ml': venv)`」を選ぶ。
- Python ライブラリの追加
    - 作業フォルダでコマンドプロンプトを起動して pip install XXX とするのが自明な方法。
    - venv が有効になった VSCode のターミナルから pip install XXX としてもいけそうな気がするが、ダメだったような気もする。（要確認）
        - VSCode から直接 Jupyter Notebook を使っている場合は、Jupyter Serverが使っている環境にインストールする必要がある。Notebook のセル上で、`%pip install XXX` とするのがいちばん簡単だろう。



