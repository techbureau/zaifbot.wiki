通貨情報の取得に使います。

```python
currency_pair_infos = ZaifCurrencyPairs()
print(currency_pair_infos['btc_jpy'])
```

### 返り値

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

ZaifCurrencyPairsオブジェクトは、初期化の際にPublicApiを通じて  
すべての通貨ペアの情報を内部にキャッシュしており、  
これにより余計なApiリクエストを削減することができます。

通貨ペアの情報を取得するときは、

```python
currency_pair_infos['任意の通貨ペア']
```
のように、辞書のようにアクセスします。
