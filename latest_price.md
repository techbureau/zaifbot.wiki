## latest_price モジュール

終値を取得するための処理を集めたモジュールです。  
現在`get_latest_price`メソッドのみです。

### get_latest_price

```python
from zaifbot.exchange.latest_price import get_latest_price
price = get_latest_price('xem_jpy')
```

通貨ペアがトークンの場合は、BotPublicApiから終値を取得し、  
そうでない場合は、BotStreamingApiを使用して終値を取得します。

トレードBot作成者は、より強化された、[[last_price|https://github.com/techbureau/zaifbot/wiki/tools#last_price]]を使用するのが良いかと思います。
