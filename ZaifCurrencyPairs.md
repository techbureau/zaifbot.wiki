通貨情報の取得に使います。

```python
currency_pair_infos = ZaifCurrencyPairs()
print(currency_pair_infos['btc_jpy'])
```

```JavaScript
{
    'is_token': False, 
    'item_unit_min': 0.0001, 
    'item_unit_step': 0.0001,
    'description': 'ビットコイン・日本円の取引を行うことができます',
    'aux_unit_min': 5.0, 
    'name': 'BTC/JPY', 
    'aux_unit_step': 5.0, 
    'event_number': 0, 
    'title': 'BTC/JPY', 
    'currency_pair': 'btc_jpy'
}
```