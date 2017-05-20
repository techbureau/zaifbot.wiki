## 関数名: send_slack_message

WEB APIを利用してslackにメッセージを送信します。

### 引数:

parameter    |required|description      |data type   | default
:----------- |:------ |:--------------- |:---------- | :----------------
slack_token  |Yes     |slack APIトークン |string      |なし
channel_id   |Yes     |channel名 or @{ユーザ名}|string |なし
message      |Yes     |送信したいメッセージ|string      |なし
username     |Yes     |Bot名            |string      |なし

* 書きのページを参考にAPIトークンを取得してください。
https://get.slack.help/hc/ja/articles/215770388-API-%E3%83%88%E3%83%BC%E3%82%AF%E3%83%B3%E3%81%AE%E7%94%9F%E6%88%90%E3%81%A8%E5%86%8D%E7%94%9F%E6%88%90