## 関数名: send_slack_message

WEB APIを利用してslackにメッセージを送信します。

### 引数:

parameter    |required|description      |data type   | default
:----------- |:------ |:--------------- |:---------- | :----------------
slack_token  |Yes     |slack APIトークン |string      |なし
channel_id   |Yes     |channel名 or @{ユーザ名}|string |なし
message      |Yes     |送信したいメッセージ|string      |なし
username     |Yes     |Bot名            |string      |なし

* 下記のページを参考にAPIトークンを取得してください。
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
>>>{ 'success': 1, 
     'return': {'bot_id': 'B5FQZ7M8T', 'ts': '1495482456.417935', 'text': '送信したいメッセージ', 'username': 'ボット名', 'subtype': 'bot_message', 'type': 'message'}
}
```

### 返り値: dictionary

* 成功時
```javascript
{ 
    'success': 1,                         # 成功の場合 1 
    'return': {
        'bot_id': 'B5FQZ7M8T', 
        'ts': '1495482456.417935',        # タイムスタンプ
        'text': '送信したいメッセージ',      # 送信したメッセージ
        'username': 'ボット名',            # channel名 or @{ユーザ名}
        'subtype': 'bot_message', 
        'type': 'message'
    }
}
```

* 失敗時
```javascript
{
    'success': 0,                     # 失敗の場合 0
    'error': 'invalid_auth'           # エラーメッセージ
}
```
