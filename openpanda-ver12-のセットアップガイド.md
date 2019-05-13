# はじめに
このWikiを見ている方は今からopenpanda上で開発をはじめられる方だと思います。
[sakai11インストールガイド](https://confluence.sakaiproject.org/pages/viewpage.action?pageId=106792022#Sakai11installguide(source)-1.0InstallPrerequisites) にsakaiのインストール内容が書いてありますが、英語で色々書いてある上不親切な箇所が多くて詰まる。なるほど分からん。まずopenpanda用じゃなくてsakai用やし。というわけで、こちらにopenpanda用のセットアップガイドを作成することにしました。皆さまがより早く開発に臨めるようになる一助になればと。

# 必要なものと手順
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
* sakai.propertiers
* .m2ファイル