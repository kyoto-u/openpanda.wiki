# 純粋Sakai21.2セットアップ手順
AlmaLinux8の1台でApache+Tomcat+MariaDB構成

下記は自分の環境用に適当に読み替えること。
* ホスト名: hogehoge.ecs.kyoto-u.ac.jp 
* MariaDBのユーザー名: XXXXXXXXX
* MariaDBのパスワード: YYYYYYYYYYYYY

## Sakai新規構築-環境準備(OSとWeb系編)
### java8のインストール
```
$ sudo dnf install java-1.8.0-openjdk-devel.x86_64
```
※java-1.8.0-openjdkだとJREしか入らないが、java-1.8.0-openjdk-devel (SDK)が必要

確認
```
$ java -version
openjdk version "1.8.0_322"
OpenJDK Runtime Environment (build 1.8.0_322-b06)
OpenJDK 64-Bit Server VM (build 25.322-b06, mixed mode)
$ javac -version
javac 1.8.0_322
```

### git client のインストール
```
$ sudo dnf install git
```

### Tomcat 用ユーザー作成
```
$ sudo useradd tomcat
```

### Maven3 のインストール
#### ダウンロードと展開
https://maven.apache.org/download.cgi から Maven3 の最新の「Binary tar.gz archive」をダウンロードする。

```
$ curl -O https://dlcdn.apache.org/maven/maven-3/3.8.5/binaries/apache-maven-3.8.5-bin.tar.gz
$ sudo mkdir /cls/
$ sudo mv apache-maven-3.8.5-bin.tar.gz /cls/
$ cd /cls/
$ sudo tar zxvf apache-maven-3.8.5-bin.tar.gz
```
#### /cls/apache-maven-3.8.5 配下の所有者をtomcatに変更する。

```
$ sudo chown -R tomcat:tomcat /cls/apache-maven-3.8.5
```
### tomcat ユーザーの .bashrc の修正

``` /home/tomcat/.bashrc ``` の ``` # User specific aliases and functions ``` の後ろに↓を追記する。

```
export MAVEN_HOME=/cls/apache-maven-3.8.5
export MAVEN_OPTS="-Xms512m -Xmx1024m "

export CATALINA_HOME=/cls/tomcat

PATH=$HOME/bin:$MAVEN_HOME/bin:$CATALINA_HOME/bin:$PATH
```

一度 tomcat ユーザーでログアウト、ログインし直してmvnコマンドを実行してみる。
```
$ sudo su - tomcat
$ mvn -version
Apache Maven 3.8.5 (3599d3414f046de2324203b78ddcf9b5e4388aa0)
Maven home: /cls/apache-maven-3.8.5
Java version: 1.8.0_322, vendor: Red Hat, Inc., runtime: /usr/lib/jvm/java-1.8.0-openjdk-1.8.0.322.b06-2.el8_5.x86_64/jre
Default locale: ja_JP, platform encoding: UTF-8
OS name: "linux", version: "4.18.0-348.20.1.el8_5.x86_64", arch: "amd64", family: "unix"
```

### Apache HTTP Server のインストール
```
$ sudo yum install httpd mod_ssl
```
セキュリティは一旦無視
#### /etc/httpd/conf.d/ssl.conf の設定
```
$ sudo cp -p /etc/httpd/conf.d/ssl.conf /etc/httpd/conf.d/ssl.conf.orig
$ sudo vi /etc/httpd/conf.d/ssl.conf
↓を追加
ServerName hogehoge.ecs.kyoto-u.ac.jp:443
ProxyPass / http://localhost:8080/ connectiontimeout=5 timeout=15
```

### firewalld で 443/tcp を開放
```
$ sudo firewall-cmd --permanent --zone=public --add-service=https
$ sudo firewall-cmd --reload
```

### Tomcatのインストール
``` https://tomcat.apache.org/download-90.cgi ``` から9系の最新版を落として展開する。

#### Tomcat 9 のダウンロードと展開
```
$ curl -O https://dlcdn.apache.org/tomcat/tomcat-9/v9.0.62/bin/apache-tomcat-9.0.62.tar.gz
$ sudo mv apache-tomcat-9.0.62.tar.gz /cls/
$ cd /cls/
$ sudo tar zxvf apache-tomcat-9.0.62.tar.gz
```


#### /cls/tomcat の作成
```
$ sudo ln -nsf /cls/apache-tomcat-9.0.62 /cls/tomcat
```

#### /cls/apache-tomcat-9.0.62 配下の所有者をtomcatに変更する。

```
$ sudo chown -R tomcat:tomcat /cls/apache-tomcat-9.0.62
```

#### 不要ディレクトリの削除

```
$ sudo su - tomcat
$ rm -rf /cls/tomcat/webapps/*
$ ls /cls/tomcat/webapps/
(何も表示されなければOK)
$ exit
```
別ユーザーから sudo でやろうとしても上手くいかない


#### UTF-8対応
```
$ sudo vi /cls/tomcat/conf/server.xml
・・・
    <Connector port="8080" protocol="HTTP/1.1"
               connectionTimeout="20000"
               redirectPort="8443" />
↓
    <Connector port="8080" protocol="HTTP/1.1"
               URIEncoding="UTF-8"
               connectionTimeout="20000"
               redirectPort="8443"
               scheme="https" secure="true"
               proxyName="hogehoge.ecs.kyoto-u.ac.jp"
               proxyPort="443"
               />
・・・
```

#### Tomcatの環境変数設定(setenv.sh)の追加

``` /cls/tomcat/bin/setenv.sh ``` を作成して下記の様な内容にする。
```
export JAVA_HOME=/usr/lib/jvm/java-1.8.0

export JAVA_OPTS="-server -d64 -Xms1g -Xmx2g -Djava.awt.headless=true -XX:+UseCompressedOops -XX:+UseConcMarkSweepGC -XX:+DisableExplicitGC"
export JAVA_OPTS="$JAVA_OPTS -Duser.language=ja -Duser.region=JP"
export JAVA_OPTS="$JAVA_OPTS -Dhttp.agent=Sakai"
export JAVA_OPTS="$JAVA_OPTS -Dorg.apache.jasper.compiler.Parser.STRICT_QUOTE_ESCAPING=false"
export JAVA_OPTS="$JAVA_OPTS -Djava.util.Arrays.useLegacyMergeSort=true"
export JAVA_OPTS="$JAVA_OPTS -Dsakai.security=$CATALINA_HOME/sakai/"
export JAVA_OPTS="$JAVA_OPTS -Duser.timezone=Asia/Tokyo"
export JAVA_OPTS="$JAVA_OPTS -Dsakai.cookieName=SAKAI2SESSIONID"
# export JAVA_OPTS="$JAVA_OPTS -Dcom.sun.management.jmxremote -Dcom.sun.management.jmxremote.port=8089 -Dcom.sun.management.jmxremote.local.only=false -Dcom.sun.management.jmxremote.authenticate=false -Dcom.sun.management.jmxremote.ssl=false"
```

#### context.xmlの修正
```
$ sudo vi /cls/tomcat/conf/context.xml
```
<Context>..</Context>の間(</Context>の直前)に下記を挿入
```
<JarScanner>
    <!-- This is to speedup startup so that tomcat doesn't scan as much -->
    <JarScanFilter defaultPluggabilityScan="false" />
</JarScanner>
```


## 環境準備(MariaDB編)

### 使用するバージョン
以前、OAさんがやってみてくれた際に上手くいったらしいMariaDB10系を採用

(参考) AlmaLinux8(というかRHEL8)には標準でMySQL系のDBが3種類使える
* MySQL 8.0
* MariaDB 10.3
* MariaDB 10.5

```
$ sudo dnf module list mysql
メタデータの期限切れの最終確認: 0:48:30 時間前の 2022年04月13日 15時11分23秒 に実施しました。
AlmaLinux 8 - AppStream
Name           Stream           Profiles                    Summary
mysql          8.0 [d]          client, server [d]          MySQL Module

ヒント: [d]efault, [e]nabled, [x]disabled, [i]nstalled
$ sudo dnf module list mariadb
メタデータの期限切れの最終確認: 0:48:36 時間前の 2022年04月13日 15時11分23秒 に実施しました。
AlmaLinux 8 - AppStream
Name          Stream         Profiles                        Summary
mariadb       10.3 [d]       client, galera, server [d]      MariaDB Module
mariadb       10.5           client, galera, server [d]      MariaDB Module

ヒント: [d]efault, [e]nabled, [x]disabled, [i]nstalled
```

MariaDB 10.3と10.5なら10.3の方がサポート期限が長い  
https://access.redhat.com/support/policy/updates/rhel8-app-streams-life-cycle

### MariaDB 10.3 のインストール
AlmaLinux8のmariadbのデフォルトバージョンが10.3なので特にバージョン指定とかは不要
```
$ sudo dnf install mariadb-server
メタデータの期限切れの最終確認: 0:49:41 時間前の 2022年04月13日 15時11分23秒 に実施しました。
依存関係が解決しました。
================================================================================
 パッケージ     Arch   バージョン                               Repo      サイズ
================================================================================
インストール:
 mariadb-server x86_64 3:10.3.28-1.module_el8.3.0+2177+7adc332a appstream  16 M
依存関係のインストール:
 mariadb        x86_64 3:10.3.28-1.module_el8.3.0+2177+7adc332a appstream 6.0 M
 mariadb-common x86_64 3:10.3.28-1.module_el8.3.0+2177+7adc332a appstream  62 k
 mariadb-connector-c
                x86_64 3.1.11-2.el8_3                           appstream 199 k
 mariadb-connector-c-config
                noarch 3.1.11-2.el8_3                           appstream  14 k
 mariadb-errmsg x86_64 3:10.3.28-1.module_el8.3.0+2177+7adc332a appstream 233 k
 perl-DBD-MySQL x86_64 4.046-3.module_el8.3.0+2064+e7669ff9     appstream 155 k
 perl-DBI       x86_64 1.641-3.module_el8.3.0+2054+fbe55708     appstream 739 k
 perl-Math-BigInt
                noarch 1:1.9998.11-7.el8                        baseos    195 k
 perl-Math-Complex
                noarch 1.59-420.el8                             baseos    107 k
 psmisc         x86_64 23.1-5.el8                               baseos    150 k
弱い依存関係のインストール:
 mariadb-backup x86_64 3:10.3.28-1.module_el8.3.0+2177+7adc332a appstream 6.1 M
 mariadb-gssapi-server
                x86_64 3:10.3.28-1.module_el8.3.0+2177+7adc332a appstream  50 k
 mariadb-server-utils
                x86_64 3:10.3.28-1.module_el8.3.0+2177+7adc332a appstream 1.1 M
モジュールストリームの有効化中:
 mariadb               10.3
 perl-DBD-MySQL        4.046
 perl-DBI              1.641

トランザクションの概要
================================================================================
インストール  14 パッケージ

ダウンロードサイズの合計: 31 M
インストール後のサイズ: 156 M
これでよろしいですか? [y/N]: y
パッケージのダウンロード:
(1/14): perl-Math-Complex-1.59-420.el8.noarch.r 695 kB/s | 107 kB     00:00
(2/14): psmisc-23.1-5.el8.x86_64.rpm            837 kB/s | 150 kB     00:00
(3/14): perl-Math-BigInt-1.9998.11-7.el8.noarch 954 kB/s | 195 kB     00:00
(4/14): mariadb-common-10.3.28-1.module_el8.3.0 417 kB/s |  62 kB     00:00
(5/14): mariadb-connector-c-3.1.11-2.el8_3.x86_ 1.8 MB/s | 199 kB     00:00
(6/14): mariadb-connector-c-config-3.1.11-2.el8 190 kB/s |  14 kB     00:00
(7/14): mariadb-errmsg-10.3.28-1.module_el8.3.0 3.0 MB/s | 233 kB     00:00
(8/14): mariadb-10.3.28-1.module_el8.3.0+2177+7  11 MB/s | 6.0 MB     00:00
(9/14): mariadb-gssapi-server-10.3.28-1.module_ 353 kB/s |  50 kB     00:00
(10/14): mariadb-backup-10.3.28-1.module_el8.3. 8.7 MB/s | 6.1 MB     00:00
(11/14): perl-DBD-MySQL-4.046-3.module_el8.3.0+ 1.8 MB/s | 155 kB     00:00
(12/14): mariadb-server-utils-10.3.28-1.module_ 4.3 MB/s | 1.1 MB     00:00
(13/14): perl-DBI-1.641-3.module_el8.3.0+2054+f 4.3 MB/s | 739 kB     00:00
(14/14): mariadb-server-10.3.28-1.module_el8.3. 9.7 MB/s |  16 MB     00:01
--------------------------------------------------------------------------------
合計                                            7.9 MB/s |  31 MB     00:03
トランザクションの確認を実行中
トランザクションの確認に成功しました。
トランザクションのテストを実行中
トランザクションのテストに成功しました。
トランザクションを実行中
  準備             :                                                        1/1
  インストール中   : mariadb-connector-c-config-3.1.11-2.el8_3.noarch      1/14
  インストール中   : mariadb-common-3:10.3.28-1.module_el8.3.0+2177+7ad    2/14
  インストール中   : mariadb-errmsg-3:10.3.28-1.module_el8.3.0+2177+7ad    3/14
  インストール中   : psmisc-23.1-5.el8.x86_64                              4/14
  インストール中   : perl-Math-Complex-1.59-420.el8.noarch                 5/14
  インストール中   : perl-Math-BigInt-1:1.9998.11-7.el8.noarch             6/14
  インストール中   : perl-DBI-1.641-3.module_el8.3.0+2054+fbe55708.x86_    7/14
  インストール中   : mariadb-connector-c-3.1.11-2.el8_3.x86_64             8/14
  インストール中   : perl-DBD-MySQL-4.046-3.module_el8.3.0+2064+e7669ff    9/14
  インストール中   : mariadb-3:10.3.28-1.module_el8.3.0+2177+7adc332a.x   10/14
  インストール中   : mariadb-backup-3:10.3.28-1.module_el8.3.0+2177+7ad   11/14
  インストール中   : mariadb-gssapi-server-3:10.3.28-1.module_el8.3.0+2   12/14
  scriptletの実行中: mariadb-server-3:10.3.28-1.module_el8.3.0+2177+7ad   13/14
  インストール中   : mariadb-server-3:10.3.28-1.module_el8.3.0+2177+7ad   13/14
  scriptletの実行中: mariadb-server-3:10.3.28-1.module_el8.3.0+2177+7ad   13/14
  インストール中   : mariadb-server-utils-3:10.3.28-1.module_el8.3.0+21   14/14
  scriptletの実行中: mariadb-server-utils-3:10.3.28-1.module_el8.3.0+21   14/14
  検証             : perl-Math-BigInt-1:1.9998.11-7.el8.noarch             1/14
  検証             : perl-Math-Complex-1.59-420.el8.noarch                 2/14
  検証             : psmisc-23.1-5.el8.x86_64                              3/14
  検証             : mariadb-3:10.3.28-1.module_el8.3.0+2177+7adc332a.x    4/14
  検証             : mariadb-backup-3:10.3.28-1.module_el8.3.0+2177+7ad    5/14
  検証             : mariadb-common-3:10.3.28-1.module_el8.3.0+2177+7ad    6/14
  検証             : mariadb-connector-c-3.1.11-2.el8_3.x86_64             7/14
  検証             : mariadb-connector-c-config-3.1.11-2.el8_3.noarch      8/14
  検証             : mariadb-errmsg-3:10.3.28-1.module_el8.3.0+2177+7ad    9/14
  検証             : mariadb-gssapi-server-3:10.3.28-1.module_el8.3.0+2   10/14
  検証             : mariadb-server-3:10.3.28-1.module_el8.3.0+2177+7ad   11/14
  検証             : mariadb-server-utils-3:10.3.28-1.module_el8.3.0+21   12/14
  検証             : perl-DBD-MySQL-4.046-3.module_el8.3.0+2064+e7669ff   13/14
  検証             : perl-DBI-1.641-3.module_el8.3.0+2054+fbe55708.x86_   14/14

インストール済み:
  mariadb-3:10.3.28-1.module_el8.3.0+2177+7adc332a.x86_64
  mariadb-backup-3:10.3.28-1.module_el8.3.0+2177+7adc332a.x86_64
  mariadb-common-3:10.3.28-1.module_el8.3.0+2177+7adc332a.x86_64
  mariadb-connector-c-3.1.11-2.el8_3.x86_64
  mariadb-connector-c-config-3.1.11-2.el8_3.noarch
  mariadb-errmsg-3:10.3.28-1.module_el8.3.0+2177+7adc332a.x86_64
  mariadb-gssapi-server-3:10.3.28-1.module_el8.3.0+2177+7adc332a.x86_64
  mariadb-server-3:10.3.28-1.module_el8.3.0+2177+7adc332a.x86_64
  mariadb-server-utils-3:10.3.28-1.module_el8.3.0+2177+7adc332a.x86_64
  perl-DBD-MySQL-4.046-3.module_el8.3.0+2064+e7669ff9.x86_64
  perl-DBI-1.641-3.module_el8.3.0+2054+fbe55708.x86_64
  perl-Math-BigInt-1:1.9998.11-7.el8.noarch
  perl-Math-Complex-1.59-420.el8.noarch
  psmisc-23.1-5.el8.x86_64

完了しました!
```

### 文字コードの修正
``` /etc/my.cnf.d/ ``` 配下の3つ設定ファイルに文字コードの設定を追加する。

※utf8mb4 は 4バイト以上対応のUTF-8対応の指定。utf8 だと3バイトしか扱えない。

```
$ sudo vi /etc/my.cnf.d/mariadb-server.cnf

[mysqld]
character-set-server = utf8mb4　←　追加

$ sudo vi /etc/my.cnf.d/client.cnf

[client]
default-character-set = utf8mb4　←　追加

$ sudo vi /etc/my.cnf.d/mysql-clients.cnf

[mysql]
default-character-set = utf8mb4　←　追加

[mysqldump]
default-character-set = utf8mb4　←　追加
```

### 起動と自動起動設定
```
$ sudo systemctl start mariadb
$ sudo systemctl enable mariadb
```

### 初期セキュリティ設定
```
$ sudo mysql_secure_installation

NOTE: RUNNING ALL PARTS OF THIS SCRIPT IS RECOMMENDED FOR ALL MariaDB
      SERVERS IN PRODUCTION USE!  PLEASE READ EACH STEP CAREFULLY!

In order to log into MariaDB to secure it, we'll need the current
password for the root user.  If you've just installed MariaDB, and
you haven't set the root password yet, the password will be blank,
so you should just press enter here.

Enter current password for root (enter for none): ←　空ENTER
OK, successfully used password, moving on...

Setting the root password ensures that nobody can log into the MariaDB
root user without the proper authorisation.

Set root password? [Y/n] ←　空ENTER
New password: {適切なパスワードを入力}
Re-enter new password: {適切なパスワードを入力}
Password updated successfully!
Reloading privilege tables..
 ... Success!


By default, a MariaDB installation has an anonymous user, allowing anyone
to log into MariaDB without having to have a user account created for
them.  This is intended only for testing, and to make the installation
go a bit smoother.  You should remove them before moving into a
production environment.

Remove anonymous users? [Y/n] ←　空ENTER
 ... Success!

Normally, root should only be allowed to connect from 'localhost'.  This
ensures that someone cannot guess at the root password from the network.

Disallow root login remotely? [Y/n] ←　空ENTER
 ... Success!

By default, MariaDB comes with a database named 'test' that anyone can
access.  This is also intended only for testing, and should be removed
before moving into a production environment.

Remove test database and access to it? [Y/n] ←　空ENTER
 - Dropping test database...
 ... Success!
 - Removing privileges on test database...
 ... Success!

Reloading the privilege tables will ensure that all changes made so far
will take effect immediately.

Reload privilege tables now? [Y/n] ←　空ENTER
 ... Success!

Cleaning up...

All done!  If you've completed all of the above steps, your MariaDB
installation should now be secure.

Thanks for using MariaDB!
```

### Sakai用の設定
```
$ mysql -u root -p
MariaDB [(none)]> create database sakai default character set utf8;
MariaDB [(none)]> grant all on sakai.* to XXXXXXXXX@'localhost' identified by 'YYYYYYYYYYYYY';
MariaDB [(none)]> grant all on sakai.* to XXXXXXXXX@'127.0.0.1' identified by 'YYYYYYYYYYYYY';
MariaDB [(none)]> flush privileges;
MariaDB [(none)]> quit
```


## Sakai構築編
tomcat ユーザーでやる

```
$ sudo su - tomcat
```

### sakai リポジトリの取得
```
$ git clone https://github.com/sakaiproject/sakai.git
$ cd sakai
$ git checkout -b 21.2 21.2
```

<!-- $ git checkout 21.x -->

### sakai.properties の作成
デフォルトファイルをコピーする。
```
$ mkdir /cls/tomcat/sakai
$ cp ~/sakai/config/configuration/bundles/src/bundle/org/sakaiproject/config/bundle/default.sakai.properties /cls/tomcat/sakai/sakai.properties
```

### local.properties の作成
新規で作成する。
```
$ vi /cls/tomcat/sakai/local.properties
# Identify your application server with a short name, unique among the servers i
n your cluster.
# choose a server id even if you are running a single app server
# DEFAULT: localhost
serverId=hogehoge.ecs.kyoto-u.ac.jp

# the DNS name of the server.
# DEFAULT: localhost
serverName=hogehoge.ecs.kyoto-u.ac.jp

# The URL to the server, including transport, DNS name, and port, if any.
# DEFAULT: http://localhost:8080
serverUrl=https://hogehoge.ecs.kyoto-u.ac.jp


# Let Sakai generate database objects on startup.
# If this is false then Sakai will NOT create tables or load default DB data on startup (it will have to be created manually)
# DEFAULT: true (from component-manager/kernel.properties)
# auto.ddl=false


## MySQL settings
username@javax.sql.BaseDataSource=XXXXXXXXX
password@javax.sql.BaseDataSource=YYYYYYYYYYYYY

vendor@org.sakaiproject.db.api.SqlService=mysql
driverClassName@javax.sql.BaseDataSource=org.mariadb.jdbc.Driver
hibernate.dialect=org.hibernate.dialect.MySQL5InnoDBDialect
url@javax.sql.BaseDataSource=jdbc:mysql://127.0.0.1:3306/sakai?useUnicode=true&characterEncoding=UTF-8
validationQuery@javax.sql.BaseDataSource=
defaultTransactionIsolationString@javax.sql.BaseDataSource=TRANSACTION_READ_COMMITTED
```

### Sakaiのインストール
```
$ cd ~/sakai/master
$ mvn clean install
$ cd ~/sakai
$ mvn clean install sakai:deploy -Dmaven.test.skip=true -Dmaven.tomcat.home=/cls/tomcat -Dsakai.home=/cls/tomcat/sakai -Djava.net.preferIPv4Stack=true
```
<!-- $ mvn clean install sakai:deploy -Dmaven.tomcat.home=/cls/tomcat -Dsakai.home=/cls/tomcat/sakai -Djava.net.preferIPv4Stack=true -->

### 一旦httpdを経由せずに直接tomcatの下記にアクセスする(Apacheを経由するとタイムアウトする)
http://hogehoge.ecs.kyoto-u.ac.jp:8080/portal  
※一時的に8080/tcpを開ける必要あり

以降はこれでアクセスできる。
https://hogehoge.ecs.kyoto-u.ac.jp/portal
