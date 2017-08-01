## Periodクラス

`'1d'`, `'1h'`, `'5m'`, `'1m'`など、  
Zaif Exchange上でのローソク足の間隔を抽象化するためのクラスです。  
(Bot作成者が直接使う場面はあまりないかと思います)

Periodクラスと書きましたが、  
正確には、Periodは`_TradePeriod`クラスを作成するためのファクトリメソッドで、  
それぞれの期間(`'1d'`, `'1h'`)は`_TradePeriod`クラスのサブクラスになっています。

### 使用例

```python
# 初期化
from zaifbot.exchange import Period
one_day = Period('1d')　# 文字列から
one_day = Period(86400) # 秒数から
one_day2 = Period(one_day) # Periodからも可能です。この場合、同一オブジェクトが返ります。

# 基本的な使い方
one_day.label => '1d'
one_day.sec => 86400
one_day.is_my_label('1d') => True
one_day.is_my_sec(7777777) => False
```