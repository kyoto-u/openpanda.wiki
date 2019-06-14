# IntelliJの使用方法およびリモートデバッグの仕方

## 
openpandaのソースを編集する際に、みなさんIDEを使われることと思います。ここでは、IDEとしてIntelliJを使った際の、プロジェクトの作り方からリモートデバッグの設定までを説明します。　　
筆者はeclipse使いなので、本当はeclipseでやりたかったのですが、リモートデバッグの構成方法がうまくいかず、断念です。余裕があればそちらでもやりたいと思います。

## IntelliJでプロジェクト作成
まずはIntelliJをダウンロードしてください。Community版(無償)で構いません。

起動すると、「IntelliJ IDEAへようこそ」と書かれたウィンドウが開くと思います。(以下、日本語化したもので説明)

新規プロジェクトの作成をクリックし、空のプロジェクトを選択すると、新規プロジェクトを作成する画面になると思います。
そこで、プロジェクト名とロケーションを入力します。ともに適当で構いません。筆者は「openpanda」「/opt/IntelliJ/openpanda」にしました。

## openpandaのインポート
ファイル->新規->既存ソースからモジュール...を選択します。
インポート先を聞かれるので、openpandaのソースのパスを教えてあげてください。

続いて、モジュールのインポート画面が出てくるので、既存モデルからモジュールを作成するでMavenを選択。
次へで、設定画面が出てきますが、特に変更する必要はないと思います。(ルートディレクトリだけ確認)

あとは次へを連打してください。特に変更箇所はありません。
完了後しばらくすると、openpandaがインポートされるはずです。

初期設定では、勝手にビルドされてエラーの嵐になっていますが、気にしない気にしない。

## リモートデバッグの構成
実行タブから構成の編集を選択します。
実行/デバッグ構成の画面が現れるので、+を押して新規構成を追加します。名前はopenpandaにでもしておいて、ポート番号は8001を設定します。他の変更は必要ありません。

ここまででIntelliJの方の設定はおしまいです。

1. $CATALINA_HOME/bin/setenv.sh に以下の行を追加する．

  export JPDA_ADDRESS=8001
  export JPDA_TRANSPORT=dt_socket

2. startup.sh ではなく，以下の要領で Tomcat を起動する．

  $ catalina.sh jpda start

デバックを押すと開始、コンソールに
Connected to the target VM, address: 'localhost:8001', transport: 'socket'
のような表示が表れたらok
確認：
openpanda/assignment/impl/src/java/org/sakaiproject/assignment/impl/AssignmentServiceImpl.java
の3212行にブレークポイント(赤四角)をつけてデバック開始。課題タブの提出数->全てをダウンロード->ダウンロードを押すとIntelliJに移行するはず。
