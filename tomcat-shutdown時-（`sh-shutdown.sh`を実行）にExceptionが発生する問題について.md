# 問題

sakai12において，以下のようなエラーがシャットダウン時に発生することがある（というか私の環境では常に発生していた）：

```
$ sh shutdown.sh 
Using CATALINA_BASE:   /opt/tomcat
Using CATALINA_HOME:   /opt/tomcat
Using CATALINA_TMPDIR: /opt/tomcat/temp
Using JRE_HOME:        /Library/Java/JavaVirtualMachines/jdk1.8.0_211.jdk/Contents/Home
Using CLASSPATH:       /opt/tomcat/bin/bootstrap.jar:/opt/tomcat/bin/tomcat-juli.jar
エラー: エージェントが例外をスローしました : java.rmi.server.ExportException: Port already in use: 8089; nested exception is: 
	java.net.BindException: Address already in use (Bind failed)
（以下略）
```

そのため，killコマンドを使っていた．

# 対処

[Shutdown tomat gracefully when debugging is on](http://quonwork.blogspot.com/2014/05/shutdown-tomat-gracefully-when.html)を参考に，環境変数 `CATALINA_OPTS` を定義し， `JAVA_OPTS` と `CATALINA_OPTS` で `Dcom.sun.management.jmxremote.port` について別のポート番号を設定するようにしてみたところ問題なくシャットダウンできるようになっている

```sh
# $CATALINA_HOME/bin/setenv.sh

# JAVA_OPTSとCATALINA_OPTSのみ抜粋
export JAVA_OPTS="-server -d64 -Xms1g -Xmx2g -Djava.awt.headless=true -XX:+UseCompressedOops -XX:+UseConcMarkSweepGC -XX:+DisableExplicitGC"
JAVA_OPTS="$JAVA_OPTS -Dhttp.agent=Sakai"
JAVA_OPTS="$JAVA_OPTS -Dorg.apache.jasper.compiler.Parser.STRICT_QUOTE_ESCAPING=false"
JAVA_OPTS="$JAVA_OPTS -Dsakai.security=$CATALINA_HOME/sakai/"
JAVA_OPTS="$JAVA_OPTS -Duser.timezone=Asia/Tokyo"
JAVA_OPTS="$JAVA_OPTS -Dsakai.cookieName=SAKAI2SESSIONID"
JAVA_OPTS="$JAVA_OPTS -Dcom.sun.management.jmxremote -Dcom.sun.management.jmxremote.port=8089 -Dcom.sun.management.jmxremote.local.only=false -Dcom.sun.management.jmxremote.authenticate=false -Dcom.sun.management.jmxremote.ssl=false"

export CATALINA_OPTS="-server -d64 -Xms1g -Xmx2g -Djava.awt.headless=true -XX:+UseCompressedOops -XX:+UseConcMarkSweepGC -XX:+DisableExplicitGC"
CATALINA_OPTS="$CATALINA_OPTS -Dhttp.agent=Sakai"
CATALINA_OPTS="$CATALINA_OPTS -Dorg.apache.jasper.compiler.Parser.STRICT_QUOTE_ESCAPING=false"
CATALINA_OPTS="$CATALINA_OPTS -Dsakai.security=$CATALINA_HOME/sakai/"
CATALINA_OPTS="$CATALINA_OPTS -Duser.timezone=Asia/Tokyo"
CATALINA_OPTS="$CATALINA_OPTS -Dsakai.cookieName=SAKAI2SESSIONID"
CATALINA_OPTS="$CATALINA_OPTS -Dcom.sun.management.jmxremote -Dcom.sun.management.jmxremote.port=8099 -Dcom.sun.management.jmxremote.local.only=false -Dcom.sun.management.jmxremote.authenticate=false -Dcom.sun.management.jmxremote.ssl=false"
```

（すべてのオプションが必要かはよくわからないがとりあえずポートのところ以外は同じ値を設定してみた）

参考 [1.4 Install Tomcat 8 | Sakai 12 install guide (source)](https://confluence.sakaiproject.org/pages/viewpage.action?pageId=107906475#Sakai12installguide(source)-1.4InstallTomcat8tomcat-intro)