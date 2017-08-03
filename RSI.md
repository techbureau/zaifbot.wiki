## RSIクラス

RSIを表現します。

### 初期化

通貨ペア、ピリオド、RSI算出の期間を指定してください。

```python
rsi = RSI(currency_pair='btc_jpy', period='1d', length=14)
```

### request_dataメソッド

```python
rsi.request_data(count=2, to_epoch_time=time.time())
```

戻り値
```python
[
    {'time': 1501599600000, 'rsi': 65.32926829268291}, 
    {'time': 1501686000000, 'rsi': 65.95376858499199}
]
```