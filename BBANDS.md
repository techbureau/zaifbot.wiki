## BBANDSクラス

ボリンジャーバンドを表現するクラスです。

### 使い方

##### 初期化

通貨ペアとピリオド、ボリンジャーバンド算出のための期間を指定してください。

```python
from zaifbot.indicators import BBANDS
bands = BBANDS(currency_pair='btc_jpy', period='1d', length=25)
```

##### request_dataメソッド

```python
bands.request_data(count=2, upbd=2, lowbd=2, to_epoch_time=time.time())
```

###### count

取得したい数。

###### to_epoch_time

末尾のタイムスタンプ

###### upbd

アッパーバンドが何標準偏差かを指定します。  
1, 2, 3 の中から指定してください。デフォルトは2です。

###### lowbd

ロワーバンドが何標準偏差かを指定します。  

戻り値
```python
[
    {'lowerband': 227442.6551839072, 'upperband': 333795.3448160928, 'time': 1501599600000}, 
    {'lowerband': 228557.00325083017, 'upperband': 335966.53521070833, 'time': 1501686000000}
]

```
