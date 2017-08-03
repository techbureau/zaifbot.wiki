## Action メソッド

Zaif ExchangeにおけるActionを抽象化するためのクラスです。

### 使い方

```python
from zaifbot.exchange import Action

bid = Action('bid')
print(bid) => 'bid'
ask = Action('ask')
print(ask) => 'ask'

# name
bid.name => 'bid'
ask.name => 'ask'

# is_my_action
bid.is_my_action('bid') => True
ask.is_my_action('sleep') => False

# opposite_action
bid.opposite_action() => 'ask'
ask.opposite_action() => 'bid'
```

## Sell, Buy クラス

予めActionが初期化されたオブジェクトです。

> Sell == Action('ask')  
> Buy == Action('bid')
  
になります。

### インポート

```python
from zaifbot.exchange.action import Sell, Buy
```
