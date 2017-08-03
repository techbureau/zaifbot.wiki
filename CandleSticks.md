## CandleSticksクラス

ローソク足の情報を表すためのクラスです。

### 使い方

#### 初期化

通貨ペア名とピリオドを指定します。

```python
btc_candles = CandleSticks(currency_pair='btc_jpy',
                           period='1d')
```

#### request_data メソッド

ローソク足データを取得します。

```python
import time 
btc_candles.request_data(count=3, to_epoch_time=time.time())
```

##### 引数

###### count

取得したいローソク足の数  

###### to_epoch_time

指定したタイムスタンプから遡って取得されます。整数で丸められます。  
デフォルトは現在のタイムスタンプです。
(上の例だと、最新から3件だけ取得しています)

##### 戻り値

```javascripts
[
    {'volume': 4902.0032, 'low': 290000.0, 'period': '1d', 'open': 309945.0, 'close': 300850.0, 'average': 317818.18306422, 'high': 335845.0, 'time': 1501513200000, 'currency_pair': 'btc_jpy', 'closed': True}, 
    {'volume': 2356.8869, 'low': 298000.0, 'period': '1d', 'open': 300860.0, 'close': 299825.0, 'average': 304673.15120361, 'high': 310560.0, 'time': 1501599600000, 'currency_pair': 'btc_jpy', 'closed': True},
    {'volume': 1005.9564, 'low': 297000.0, 'period': '1d', 'open': 299825.0, 'close': 301810.0, 'average': 300421.51255661, 'high': 303180.0, 'time': 1501686000000, 'currency_pair': 'btc_jpy', 'closed': True}
]
```
