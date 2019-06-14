# IntelliJの使用方法

## 
openpandaのソースを編集する際に、みなさんIDEを使われることと思います。
ここでは、IDEとしてIntelliJを使った際の、プロジェクトの作り方からリモートデバッグの設定までを説明します。
筆者はeclipse使いなので、本当はeclipseでやりたかったのですが、リモートデバッグの構成方法がうまくいかず、断念です。余裕があればそちらでもやりたいと思います。

## IntelliJでプロジェクト作成
まずはIntelliJをダウンロードしてください。Community版(無償)で構いません。
起動すると、「IntelliJ IDEAへようこそ」と書かれたウィンドウが開くと思います。(以下、日本語化されたもので説明)
新規プロジェクトの作成をクリックし、空のプロジェクトを選択すると、新規プロジェクトを作成する画面になると思います。
そこで、プロジェクト名とロケーションを入力します。ともに適当で構いません。筆者は"openpanda" "/opt/IntelliJ/openpanda"にしました。

## openpandaのインポート
ファイル->新規->既存ソースからモジュール...を選択します。
インポート先を聞かれるので、openpandaのソースのパスを教えてあげてください。
続いて、モジュールのインポート画面が出てくるので、
既存モデルからモジュールを作成するでMavenを選択
デバックの構成
実行->構成の編集->+を押し新規構成の追加
任意の名前とPort:8001を設定し、OK
デバックを押すと開始、コンソールに
Connected to the target VM, address: 'localhost:8001', transport: 'socket'
のような表示が表れたらok
確認：
openpanda/assignment/impl/src/java/org/sakaiproject/assignment/impl/AssignmentServiceImpl.java
の3212行にブレークポイント(赤四角)をつけてデバック開始。課題タブの提出数->全てをダウンロード->ダウンロードを押すとIntelliJに移行するはず。



翻訳は `.properties` ファイルを変更することで行うことができます．
翻訳元のファイルが `*.properties` のとき，その日本語への翻訳ファイルは `*_ja.properties` です．
`*_ja.properties` ファイルではユニコードエスケープで表された翻訳文が記述されています．
これを実際の日本語に変換するために例えば `native2ascii` コマンドを使うことができます．