## tools モジュール

tradeに使用するツールを提供します。  
現在は、`last_price`のみです。

### last_price

指定した通貨、タイムスタンプの終値を取得します。  
タイムスタンプを指定しなければ、現在の終値を取得します。

#### タイムスタンプ指定なし

```python
from zaifbot.trade.tools import last_price
price = last_price('xem_jpy')
print(price)
#=> 19.8
```

#### タイムスタンプ指定あり

```python
from zaifbot.trade.tools import last_price
import time

yesterday = time.time() - 86400
price = last_price('xem_jpy', timestamp=yesterday)
print(price)
#=> 18.9
```
#### ※

タイムスタンプを指定しない場合は、[[get_latest_price|latest_price#latest_price-%E3%83%A2%E3%82%B8%E3%83%A5%E3%83%BC%E3%83%AB]]メソッドを使用し、  
タイムスタンプを指定した場合は、CandleSticksクラスを内部的に利用しています。
