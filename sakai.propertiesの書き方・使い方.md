sakaiでは、sakai.propertiesファイルで絶対パスを取得したりするのですが、慣れないやり方だったのでまとめます。

# 場所
/sakai/sakai.properties
# sakai.propertiesの書き方
.propertiesファイルは、 `<キー> = <値>` で羅列します。

例えば、`\webapp\sakai-assignment-tool` を指定したい場合

```code:sakai.properties
キー = \webapp\sakai-assignment-tool
```

これだけでいいです。

# sakai.propertiesの使い方
`import org.sakaiproject.component.api.ServerConfigurationService;`

これを使ってsakai.propertiesを参照します。多分もともとimportされてます。

`@Setter private ServerConfigurationService serverConfigurationService;`

これももともと宣言されてるかと。

## Boolean値を返す
`serverConfigurationService.getBoolean("キー", デフォルト値);`

デフォルト値はtrueかfalseです。sakai.propertiesから取ってこれなかった場合に使われます。

## String値を返す
`serverConfigurationService.getString("キー", "デフォルト値");`

デフォルト値もStringで与えてあげるだけですね。