## ADXメソッド

ADXを表現するクラスです。

### 初期化

通貨ペア、ピリオド、ADX算出に使用する期間を指定します。

```python
adx = ADX(currency_pair='btc_jpy', period='1d', length=14)
```
### request_dataメソッド

```python
adx.request_data(count=2, to_epoch_time=time.time())
```

戻り値
```python
[
    {'time': 1501599600000, 'adx': 9.15039953405466}, 
    {'time': 1501686000000, 'adx': 9.797533605559064}
]

```
