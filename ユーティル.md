汎用的なメソッドを提供します。

## インポート
```python
from zaifbot.modules.utils import *
```

## メソッド

### get_current_last_price

指定した取引ペアの現在の終値を取得します。

```python
get_current_last_price('btc_jpy')
=> {'timestamp': '2017-05-15 12:06:12.508221', 'last_price': 210165.0}
```

### get_more_executable_price

価格を取引ペアの単位取引量により丸めます。  
値を丸めることにより、価格変動による注文の実行漏れを防ぎやすくします。

```python
get_more_executable_price('btc_jpy', 100.1234, is_buy=True)
=> 105.0

get_more_executable_price('btc_jpy', 100.1234, is_buy=False)
=> 100.0
```
※ is_buyは必ずキーワード引数で指定してください

### get_round_amount

通貨量を取引可能な最小単位で丸めます。

```python
get_round_amount('btc_jpy', 5.12336642121212)
=> 5.1233
```
### get_buyable_amount

指定した通貨の購入可能な量を返します。

```python
get_buyable_amount('btc_jpy', amount=10000, price=140000)
=> 0.0714
```

上記の例だと、btcが140000の時、10000で購入可能なのは0.0714btcという意味です。  
priceに現在の終値、amountに自分の残高を入れて計算するのが基本的な用途です。
