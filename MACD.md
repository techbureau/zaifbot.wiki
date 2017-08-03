## MACDクラス

macdを表現するクラスです

### 初期化

```python
macd = MACD(currency_pair='btc_jpy', period='1d', short=12, long=26, signal=9)
```

short: 短期の移動平均線  
long: 長期の移動平均線  
signal: シグナル

### request_dataメソッド

```python
macd.request_data(count=2, to_epoch_time=time.time())
```

戻り値
```python
[
    {'macd': 5182.119313135743, 'macdhist': 5064.348898534165, 'time': 1501599600000, 'macdsignal': 117.77041460157812}, 
    {'macd': 5502.921686849324, 'macdhist': 4308.121017798197, 'time': 1501686000000, 'macdsignal': 1194.8006690511272}
]

```