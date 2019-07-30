# はじめに
このWikiを見ている方は今からopenpanda上で開発をはじめられる方だと思います。  
[sakai11インストールガイド](https://confluence.sakaiproject.org/pages/viewpage.action?pageId=106792022#Sakai11installguide(source)-1.0InstallPrerequisites) にsakaiのインストール内容が書いてありますが、英語で色々書いてある上不親切な箇所が多くて詰まる。なるほど分からん。  
まずopenpanda用じゃなくてsakai用だがどこを変えたらいいのか。  
というわけで、こちらにopenpanda用のセットアップガイドを作成することにしました。  
皆さまがより早く開発に臨めるようになる一助になればと。

# これから用意するもの
## 前提
このレポジトリを開いているということは、最低限gitに関するセットアップは終わっているという前提でお話しします。要するに
* gitのインストール
* openpandaレポジトリのクローン

は各自の環境で終えているということで。終わっていない場合は先にやっておいてください。

## 必要なもの
では今から必要なものは結局何なのか。それらを以下に列挙します。
* Java 1.8
* Maven 3.0 or later
* Tomcat 8
* mysql5.1~5.5
* mysqlのコネクター
* sakai.propertiesファイル
* settings.xmlファイル

実はこんな感じに先ほど挙げたsakai11のインストールガイド以上に必要なものがあります。それに、どれをどのディレクトリに置いたらいいのか分かりにくい。そういうところの説明があればスムーズに環境構築を終えれると思ったので、以下にその手順を説明します。  
*なお、筆者がMacにて環境構築を行ったため、以下はMacでの環境構築手順やディレクトリの配置となります。自分の環境と違う際はご容赦ください。*

# 手順
以下、sakai11インストールガイドと同様の添字を振って順に解説していくことにします。  
コードは全てターミナルに打ち込んでください。
## 1.1 Javaのバージョンの確認
```
$ java -version
```
出力に以下のような1文が含まれていればJava 1.8がインストールされています。
```
java version "1.8.xxx"
```

### 1.1.1 Javaの環境変数の設定
```
$ vi ~/.bash_profile
```
.bash_profileを書きかえるので、以下の文章を追記してください。.bash_profileが無い場合はそのまま保存して作成しましょう。
```
# Setting PATH for Java 1.8
export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.x.x.x.jdk/Contents/Home
export PATH=$PATH:$JAVA_HOME/bin
```
jdk1.8以下は自身の環境に合わせて書きかえてください。

## 1.3 Maven 3のインストール
これはMacに標準でインストールされていないのですが、インストールされているかとりあえず確認
```
$ mvn -version
```
出力に以下のような1文が含まれていればmaven 3がインストールされています。
```
Apache Maven 3.x.x
```
なかったらインストール。今回はHomebrewを使用したインストール方法を例示しておきます。
(Homebrewのインストール)
```
$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
Homebrewをインストールすると、brewコマンドでmavenもインストールすることができます。
```
$ brew install maven
```
インストールを終えたら、`$ mvn -version`でインストールできたか確認してください。

### 1.3.1 Mavenの環境変数の設定
```
$ vi ~/.bash_profile
```
Javaと同じですね。先ほど記入した下にでも追記しておいてください。
```
# Setting PATH for MAVEN 3.x.x
export MAVEN_HOME=/usr/local/Cellar/maven/3.x.x
export PATH=$PATH:$MAVEN_HOME/bin
export MAVEN_OPTS='-Xms512m -Xmx1024m'
```
brewコマンドでインストールした人は、/usr/local/Cellar/以下にインストールされているはずですが、他の方法でインストールされた方はmavenの存在するパスを探して書きかえてください。x.xはJava同様自身の環境にインストールしたバージョンに。

## 1.4 Tomcat 8のインストール
[Apache Tomcat](http://tomcat.apache.org/)をインストールします。現在openpandaではTomcat 8を使うので、 [該当するページ](https://tomcat.apache.org/download-80.cgi)から、Binary DistributionsのうちCoreにあるtar.gzをクリックしてダウンロードしてください。

Tomcatの環境変数の設定
```
$ vi ~/.bash_profile
```
同様に。
```
# Setting PATH for Tomcat 8.x.x
#export CATALINA_HOME=/Users/USER_NAME/Tomcatのパス/apache-tomcat-8.x.x
#export PATH=$PATH:$CATALINA_HOME/binexport PATH="/usr/local/opt/mysql@5.5/bin:$PATH"
```

**settings.xmlを追加**  
ここで一旦ガイドから脱線。Tomcatの設定を終えてキリがいいので、sakaiをデプロイする際のsettingsファイルを追加しておきます。  
場所は.m2以下。隠しファイルなので`$ ls -a`と打ち込んでもらうと出ます。無い場合は作ってください。作ったら以下のようにしてsettings.xmlも作りましょう。
```
$ cd .m2
$ vi settings.xml
```
中身はこのままです。
```xml:settings.xml
<settings xmlns="http://maven.apache.org/POM/4.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                              http://maven.apache.org/xsd/settings-1.0.0.xsd">
  <profiles>
    <profile>
      <id>tomcat5x</id>
      <activation>
        <activeByDefault>true</activeByDefault>
      </activation>
      <properties>
        <appserver.id>tomcat5x</appserver.id>
        <appserver.home>${env.CATALINA_HOME}</appserver.home>
        <maven.tomcat.home>${env.CATALINA_HOME}</maven.tomcat.home>
        <sakai.appserver.home>${env.CATALINA_HOME}</sakai.appserver.home>
        <surefire.reportFormat>plain</surefire.reportFormat>
        <surefire.useFile>false</surefire.useFile>
      </properties>
    </profile>
  </profiles>
</settings>
```

## 2.0 openpandaレポジトリをclone
[これ](https://github.com/kyoto-u/openpanda.git)をcloneしてください。gitコマンドでもGitHubのサイト上でもアプリ上でも何でもいいです。

## 3.1 データベースを作成
今回ローカル環境ではMySQLを使います。[対応しているバージョン](https://confluence.sakaiproject.org/display/DOC/Sakai+11+database+support)を見ていただければ分かるように、けっこう古いです。筆者が構築した当時この中でHomebrewでインストールできるものが5.5系しかなかったのでこれを入れました。
```
$ brew search mysql
```
mysql@5.5っていうのが見つかったのでこれで。
```
$ brew install mysql@5.5
```
続いて、$CATALINA_HOME/lib以下にMySQLのコネクターを入れる必要があります。当時は[mysql-connector-java-5.1.47.tar.gz](https://dev.mysql.com/downloads/connector/j/5.1.html)をダウンロードしました。Windowsのアイコンしか書いてないやんけって思うかもしれませんが、大丈夫でした。"No thanks, just start my download."っていうのをクリックすればアカウントを作ることなくダウンロードできます。  
そしてダウンロードしたものを展開し、.jarファイルを$CATALINA_HOME/libに配置しましょう。-bin.jarじゃなくて.jarの方です。

**sakai.propertiesファイルの作成**  
本家sakai11インストールガイドで1番分かりにくいところです。どこに作成するかというと、$CATALINA_HOME/sakai以下です。まずsakaiディレクトリを作ってください。その下に書きます。中身は本家ガイドの通りです。
``` diff
username@javax.sql.BaseDataSource= sakaiuser //ここを自分のsqlのユーザ名に
password@javax.sql.BaseDataSource= sakaipassword //ここを自分のsqlのパスワードに

## MySQL settings
vendor@org.sakaiproject.db.api.SqlService=mysql
driverClassName@javax.sql.BaseDataSource=com.mysql.jdbc.Driver
hibernate.dialect=org.hibernate.dialect.MySQL5InnoDBDialect
url@javax.sql.BaseDataSource=jdbc:mysql://127.0.0.1:3306/sakaidatabase //ここを自分のsqlのデータベース名に?useUnicode=true&characterEncoding=UTF-8
validationQuery@javax.sql.BaseDataSource=select 1 from DUAL
defaultTransactionIsolationString@javax.sql.BaseDataSource=TRANSACTION_READ_COMMITTED
```
これだけでした。分かりにくい。

**データベースの設定**   
先ほど記入したデータベースを作成したのち、ユーザに権限を与えましょう。

``` 
$ mysql.server start
$ mysql -u root -p
```
root権限で入ります。(インストールした時点ではパスワードが設定されていないので、`$ mysql -u root `で入れますね。)
以下のようにコマンドを打ってみてください。ユーザ名、パスワード、データベース名はお好きにどうぞ。
``` 
mysql> create database sakaidatabase default character set utf8;
Query OK, 1 row affected (0.00 sec)

mysql> grant all on sakaidatabase.* to sakaiuser@'localhost' identified by 'sakaipassword';
Query OK, 0 rows affected (0.00 sec

mysql> grant all on sakaidatabase.* to sakaiuser@'127.0.0.1' identified by 'sakaipassword';
Query OK, 0 rows affected (0.00 sec)

mysql> flush privileges;
Query OK, 0 rows affected (0.00 sec)

mysql> quit
```

## 4.0 ビルド、デプロイした後にTomcatでSakaiを起動する
ここで、マスタープロジェクトをインストールします。  
まず、openpandaレポジトリのpom.xmlファイルがある場所へ移動し、targetディレクトリを削除した後JARをローカルレポジトリにインストール。  
コマンドはこれだけ。
``` 
$ cd openpandaレポジトリのパス/master
$ mvn clean install
```
SUCCESSと表示されたら親ディレクトリに移動し、デプロイしましょう。
``` 
$ cd .. //親ディレクトリに移動
$ mvn clean install sakai:deploy -Dmaven.tomcat.home=$CATALINA_HOME

```
コーヒーでも飲みながら気長に待ってください。SUCCESSと出たらこれで環境構築終了です！お疲れ様でした。

**Tomcatの起動**  
さあ、あとはサーバを起動して下さい。  
起動
```
sh startup.sh
```
停止
```
sh shutdown.sh
```
これで、http://localhost:8080/portal が開けばOK。MySQLも起動をお忘れなく。  

### モジュールごとにビルドする
プロジェクトは複数のモジュールから構成されていて、それらは親ディレクトリの直下にフォルダ別になって格納されています。モジュールはそのフォルダでビルドを実行することで個別にビルドすることができ、修正したモジュールのみをビルドし直すことでビルド時間が短縮できます。

（例）`user`モジュールを修正したとき
```bash
openpanda$ cd user
user$ mvn clean install sakai:deploy -Dmaven.tomcat.home=$CATALINA_HOME
```
または、`-f` オプションでpomファイルを明示的に指定することでも実現できます。
```
openpanda$ mvn clean install sakai:deploy -Dmaven.tomcat.home=$CATALINA_HOME -f user/pom.xml
```
# あとがき
環境構築が終わってから書いているので序盤の詰みポイントは特にあやふやです。あとそれぞれの概念についての説明をほとんどしていないのでこれを脳死でコピペすると何にも分からないまま開発開始してしまいそう。何かあったら追記してください。


# 追記：デプロイの時間短縮
4.0のデプロイですが、下記のように書けばtestが実行されなくなるので、時間短縮できます。
```
$ mvn clean install sakai:deploy -Dmaven.tomcat.home=$CATALINA_HOME -Dmaven.test.skip=true
```