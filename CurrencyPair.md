## CurrencyPairクラス

通貨ペアを抽象化して表現するためのクラスです。  
Zaif Exchangeで使用可能な通貨ペアが使用可能です。

### 使い方

```python
from zaifbot.exchange import CurrencyPair

btc_jpy = CurrencyPair('btc_jpy')
print(btc_jpy)　# => 'btc_jpy'
btc_jpy.name # =>'btc_jpy'
btc_jpy.info # => infomation of btc_jpy
btc_jpy.is_token #=> False
```