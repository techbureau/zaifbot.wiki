# SMA取得

## 関数名: get_sma

SMA（単純移動平均線）情報を取得します。

### 引数:

parameter    |required|description      |data type   | default
:----------- |:------ |:--------------- |:---------- | :----------------
currency_pair|No      |取得する通貨ペア    |(例)btc_jpy　|btc_jpy
period       |No      |取得する間隔       |(例)1d      |1d
count        |No      |取得する件数       |numerical   |1000
to_epoch_time|No      |終了タイムスタンプ  |unix time   |取得時のカレントタイム
length       |No      |SMA算出に用いる期間 |numerical   |20
* 取得する通貨ペアは以下が指定可能です
  * btc_jpy: ビットコイン/日本円取引
  * mona_jpy: モナコイン/日本円取引
  * mona_btc: モナコイン/ビットコイン取引 
* 取得する間隔は以下が指定可能です  
  1d: 1日毎/ 12h: 12時間毎/ 8h: 8時間毎/ 4h: 4時間毎/ 1h: 1時間毎  
  30m: 30分毎/ 15m: 15分毎/ 5m: 5分毎/ 1m: 1分毎  
* 取得する件数: 最大1000件まで

### 使い方
クラスをインポートし、下記例の用に使用してください
```python
from zaifbot.moving_average import get_sma

# get_sma(取得する通貨ペア, 取得する間隔, 取得する件数, 終了タイムスタンプ, SMA算出に用いる期間)
sma = get_sma('btc_jpy', '1d', 5, 1488207600, 5)
print(sma)
>>>{
        'success': 1, 
        'return': {
            'sma': [
                {'time_stamp': 1488034800, 'close': 134160.0, 'moving_average': 133485.0, 'closed': True}
            ]
        }
    }
```
### 返り値: dictionary
* 成功時
```javascript
{
    'success': 1,                                       #成功の場合 1
    'return': {
        'sma': [
            {
                'close': 121115.0,                      #終値
                'closed': True,                         #確定の場合 True
                'time_stamp': 1487430000,               #時間、エポックタイム
                'moving_average': 120064.0              #単純移動平均
            },
            {
                'close': 121650.0,                      
                'closed': True,                         
                'time_stamp': 1487516400,               
                'moving_average': 120910.0              
            }
        ]
    }
}
```
* 失敗時
```javascript
{
    'success': 0,                                        #失敗の場合 0
    'error': 'failed to set up moving average'           #エラーメッセージ
}
}
```



# EMA取得

## 関数名: get_ema

EMA（指数移動平均）情報を取得します。

### 引数:

 parameter   | required| description     | data type   | default
:----------- |:------- |:--------------- |:---------- |:------
currency_pair|No       |取得する通貨ペア    |(例)btc_jpy　|btc_jpy
period       |No       |取得する間隔       |(例)1d      |1d
count        |No       |取得する件数       |numerical   |1000
to_epoch_time|No       |終了タイムスタンプ  |unix time   |取得時のカレントタイム
length       |No       |EMA算出に用いる期間 |numerical   |20
* 取得する通貨ペアは以下が指定可能です
  * btc_jpy: ビットコイン/日本円取引
  * mona_jpy: モナコイン/日本円取引
  * mona_btc: モナコイン/ビットコイン取引
* 取得する間隔は以下が指定可能です  
  1d: 1日毎/ 12h: 12時間毎/ 8h: 8時間毎/ 4h: 4時間毎/ 1h: 1時間毎  
  30m: 30分毎/ 15m: 15分毎/ 5m: 5分毎/ 1m: 1分毎  
* 取得する件数: 最大1000件まで

### 使い方
クラスをインポートし、下記例の用に使用してください
```python
from zaifbot.moving_average import get_ema

# get_ema(取得する通貨ペア, 取得する間隔, 取得する件数, 終了タイムスタンプ, EMA算出に用いる期間)
ema = get_ema('btc_jpy', '1d', 5, 1488207600, 5)
print(ema)
>>>{
       'success': 1, 
       'return': {
           'ema': [
               {'moving_average': 0.0, 'closed': True, 'close': 121115.0, 'time_stamp': 1487430000}
           ]
       }
   }
```
### 返り値: dictionary

* 成功時
```javascript
{
    'success': 1,                                        #成功の場合 1
    'return': {
        'ema': [
            {
                'moving_average': 120050.44601940765,    #指数移動平均
                'time_stamp': 1487430000,                #時間、エポックタイム
                'closed': True,                          #確定の場合 True
                'close': 121115.0                        #終値
            },
            {
                'moving_average': 120583.6306796051,     
                'time_stamp': 1487516400,                
                'closed': True,                          
                'close': 121650.0                        
            }
        ]
    }
}
```
* 失敗時
```javascript
{
    'success': 0,                                        #失敗の場合 0
    'error': 'failed to set up moving average'           #エラーメッセージ
}
```