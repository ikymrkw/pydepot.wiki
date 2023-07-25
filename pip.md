pip は Python のパッケージ管理ツール。

pip の setup.py をもってきて実行するか、OSのパッケージとしてインストールする (例: `apt-get install pip`)。

----

pip 自身をアップデートする： `pip install -U pip` (-U は --upgrade の短縮形。`python -m pip ...` のほうがお行儀はよいが普通は左記でもOK)

pip のヘルプを表示: `pip --help`

pip のあるコマンド (例: install) のヘルプを表示: `pip install --help`

コマンドに依らず、`-v` オプションで詳細表示。3回まで重複して詳細度を上げられる。

----

パッケージ hoge をインストール: `pip install hoge`

インストール済みの全パッケージを一覧: `pip list` (しばしば `| grep hoge` する)

パッケージ hoge をアップグレード: `pip install -U hoge`

アップグレード可能なパッケージを一覧: `pip list --outdated`

特定のバージョンのパッケージ hoge 1.2.3 をインストール: `pip install hoge==1.2.3` (アップグレード／ダウングレードしたいなら `-U` をつける)

インストール済みパッケージをバージョン情報付きで表示: `pip freeze` (しばしば `> requirements.txt` とする)

パッケージ hoge の詳細情報を表示: `pip show hoge`

----

パッケージの依存関係をツリー形式で表示するには `pipdeptree` というツールを使うと便利。これ自体がパッケージとして提供されている。

```
pip install pipdeptree
pipdeptree
pipdeptree -p hoge  # 特定のパッケージの依存関係を表示
```