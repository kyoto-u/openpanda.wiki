Transifex を使って Sakai の翻訳を行う方法を述べます．
通常の翻訳で Transifex を使う必要はあまりないかもしれませんが，
大量の文章をスクリプトで変換しようとする場合などは有効です．

# 翻訳の仕組み
Sakai の他言語対応は拡張子が `.properties` のファイルにより行われています．
Sakai の翻訳は翻訳支援システムである Transifex で行われています．
Transifex からは　Sakai のための `.po` ファイルが入手でき，
`.properties` ファイルはこの `.po` ファイルから生成されます．
Transifex とローカルの `.po` ファイル間のやり取りは l10n ツールによって簡単に行うことができます．

# 環境
## ソフトウェアのインストール
- Python 2.x （3.x でも大丈夫かもしれない）
- pip
- Git
- GitHub アカウント
- Transifex アカウント
    - Sakai のグループにメンバーとして登録されていることが必要

## レポジトリをクローン
Sakai または OpenPandA を Git を用いてクローンし，そのディレクトリの下に l10n をクローンします．
```
$ git clone git@github.com:kyoto -u/openpanda.git
$ cd ./openpanda
$ git clone git@github.com:JaSakai/l10n.git
```

## Transifex クライアントツールのインストール
Transifex と自分の PC 間で翻訳ファイルをやり取りするためのツール tx をインストールします．
```
$ pip install transifex -client
$ pip install -upgrade transifex -client
```