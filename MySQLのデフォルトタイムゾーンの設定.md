tomcatのログに
```
java.sql.SQLException: The server time zone value 'hogehoge' is unrecognized or represents more than one time zone. You must configure either the server or JDBC driver (via the serverTimezone configuration property) to use a more specifc time zone value if you want to utilize time zone support.
```
のようなエラーが出て起動できなかった場合，デフォルトのタイムゾーンの設定を設定ファイルに追記すると起動できるようになります。

MySQLの設定ファイル（Windows: `my.ini`、その他: `my.cnf`）に
```my.ini
[mysqld]
（もとからある各種設定）
default-time-zone = +9:00
```
のように [mysqld] セクションに `default-time-zone = +9:00` を追記し，MySQLを再起動します．


（注1）Windows10，MySQL Community Server 8.0.15 で再現・確認しました

（注2）Windowsの場合，設定ファイルは `C:\ProgramData\MySQL\MySQL Server 8.0` にあります

参考
- [MySQL :: MySQL 8.0 Reference Manual :: 5.1.14 MySQL Server Time Zone Support](https://dev.mysql.com/doc/refman/8.0/en/time-zone-support.html)