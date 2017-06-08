※編集途中です。

[zaifApi](https://github.com/techbureau/zaifapi)のZaifPublicApi, ZaifTradeApiのラッパークラスになります。  
ですのでそちらの方も確認していただけると幸いです。

### 何のためのクラスか?

zaifapiにあるクラスに、apiリクエストの自動リトライ、例外処理等を加えたクラスになります。  
ですので、botを作成される方はこちらのクラスを使っていただけると良いかと思います。

## BotPublicApi

公開情報を取得するためのクラスです。

### 初期化

```python
from zaifbot.modules.api.wrapper import BotPublicApi

public_api = BotPublicApi()
```

### メソッド

#### last_price

終値を取得します。

```python
public_api.last_price('btc_jpy')
# => {'last_price': 215590.0}
```

#### ticker

ティッカーを取得します。

```python
public_api.ticker('btc_jpy')
# =>
 {
     'last': 215490.0,
     'high': 216820.0,
     'low': 208755.0, 
     'vwap': 213813.9576, 
     'volume': 12837.7234, 
     'bid': 215475.0, 
     'ask': 215490.0
}
```
### trades

全ての取引履歴を取得します。

```python
public_api.trades('btc_jpy')
# =>
[
    {
        "date": 1491756592,
        "price": 135340.0,
        "amount": 0.02,
        "tid": 43054307,
        "currency_pair": "btc_jpy",
        "trade_type": "ask"
    },
    {
        "date": 1491756591,
        "price": 135345.0,
        "amount": 0.01,
        "tid": 43054306,
        "currency_pair": "btc_jpy",
        "trade_type": "bid"
    },
    ...
]
```

#### depth

板情報を取得します。

```python
public_api.depth('btc_jpy')
# =>
{
    "asks": [
        [
            134875.0,
            0.0063
        ],
        [
            134885.0,
            0.1639
        ],
        ...
    ],
    "bids": [
        [
            134870.0,
            0.01
        ],
        [
            134865.0,
            0.3066
        ],
        ...
    ]
}
```

#### currency_pairs

取引ペアの情報を取得します。

```python
public_api.currency_pairs('btc_jpy)
# =>
[
    {
        "name": "BTC/JPY",
        "title": "BTC/JPY",
        "currency_pair": "btc_jpy",
        "description": "ビットコイン・日本円の取引を行うことができます",
        "is_token": false,
        "event_number": 0,
        "item_unit_min": 0.0001,
        "item_unit_step": 0.0001,
        "aux_unit_min": 5.0,
        "aux_unit_step": 5.0
    }
]
```
引数にallを指定した場合、全ての取引ペアの情報を取得します。

#### currencies

通貨の情報を取得します。

```python
public_api.currencies('btc')
# =>
[
    {
        "name": "btc",
        "is_token": false
    }
]
```
引数にallを指定した場合、全ての通貨の情報を取得します。

#### everything

```python
public_api.currencies('btc')
```

メソッドの詳細、そのほかのメソッドについては、  
[公開APIドキュメント](https://techbureau-api-document.readthedocs.io/ja/latest/public/index.html)をご確認ください。

## ZaifTradeApi

アカウント情報の取得や、取引を行うためのクラスです。

### 初期化

```python
from zaifbot.modules.api.wrapper import BotTradeApi
trade_api = BotTradeApi(api_key, api_secret)
```
※preset_keysメソッドを使って事前にkeyを設定することが可能です。

```python
from zaifbot.bot_common import preset_keys
from zaifbot.modules.api.wrapper import BotTradeApi

preset_keys(key, secret)
# プロセス起動中のみ環境変数にkeyが保存されます。

trade_api = BotTradeApi()
# keyを指定しなくても初期化されます。
```

### メソッド

#### get_info
```python
trade_api.get_info()
```
#### get_info2
```python
trade_api.get_info()
```
#### get_personal_info
```python
trade_api.get_personal_info()
```
#### get_id_info
```python
trade_api.get_id_info()
```
#### trade_history
```python
trade_api.trade_history()
```
#### active_orders
```python
trade_api 
```
#### withdraw_history
```python
trade_api 
```
#### deposit_history
```python
trade_api 
```
#### withdraw
```python
trade_api 
```
#### cancel_order
```python
```
#### trade
```python
trade_api 
```
#### get_header
```python
trade_api 
```

メソッドの詳細、そのほかのメソッドについては、  
[トレードAPIドキュメント](https://techbureau-api-document.readthedocs.io/ja/latest/trade/index.html)をご確認ください。