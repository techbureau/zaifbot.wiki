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

### 使い方:
クラスをインポートし、下記例の様に使用してください
```python
from zaifbot.bot_common.slack_notifier import send_slack_message

token = 'APIトークン'
channel_id = '@ユーザ名'
message = '送信したいメッセージ'
username = 'ボット名'
print(send_slack_message(token, channel_id, message, username))
>>>{'ok': True, 
    'message': {
       'subtype': 'bot_message', 'ts': '1495287774.763324', 'username': 'ボット名', 'type': 'message', 'text': '送信したいメッセージ', 'bot_id': 'B5FQZ7M8T'},
    'ts': '1495287774.763324', 
    'channel': 'D5FT32RBL'}
```

### 返り値: dictionary

* 成功時
```javascript
{
    'ok': True,                        # 成功の場合True 
    'message': {                       # 送信した情報 
       'subtype': 'bot_message',
       'ts': '1495287774.763324',      # タイムスタンプ
       'username': 'ボット名',          # channel名 or @{ユーザ名}
       'type': 'message',             
       'text': '送信したいメッセージ',    # 送信したメッセージ
       'bot_id': 'B5FQZ7M8T'
    },
    'ts': '1495287774.763324',        # タイムスタンプ 
    'channel': 'D5FT32RBL'　　　　　　　 # channel
}
```

* 失敗時
```javascript
{
    'ok': False,                      # 失敗の場合False 
    'error': 'invalid_auth'           # エラーメッセージ
}
```
