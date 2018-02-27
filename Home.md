Welcome to the openpanda wiki!

# PandA ノウハウ

## カスタムスキンの作成
Sakai 12 ではデフォルトスキン(Morpheus)のディレクトリは `sakai/library/src/morpheus-master` です．
例えば `PandA-skin` という名前のカスタムスキンを作成したい場合， `morpheus-master` を `PnadA-skin` という名前でコピーします．
```
$ cd sakai/library/src
$ cp -r ./morpheus-master ./PandA-skin
```
`PandA-skin/sass/_default.scss` を編集することで大まかなスキンの変更ができます．
微調整をしたい場合は `PandA-skin/sass/` の下にあるファイル/ディレクトリから変更したい部分に対応する箇所を探し修正してください．