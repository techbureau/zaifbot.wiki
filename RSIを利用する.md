``## get_rsiメソッド

### 使い方

#### インポート

```python
from zaifbot.modules.indicators.rsi import get_rsi
```

#### 使用方法

```python
rsi = get_rsi('btc_jpy', period='1d', count=5, length=14, to_epoch_time=int(time.time())):
```

#### 引数

parameter    |required|description      |data type   | default
:----------- |:------ |:--------------- |:---------- | :----------------
currency_pair|Yes　   |取得する通貨ペア    |(例)btc_jpy　|なし
period       |No      |取得する間隔       |(例)1d      |1d
count        |No      |取得する件数       |numerical   |5
to_epoch_time|No      |終了タイムスタンプ  |unix time   |取得時のカレントタイム
length       |No      |RSI算出に使用する期間 |numerical   |14

#### 返り値

```JavaScript
{
    'success': 1, 
        'return': {
            'RSIs': [
                {
                    'timestamp': 1494514800, 
                     'rsi': 87.463556851311949
                }, 
                ...
                {
                    'timestamp': 1494543600,
                    'rsi': 82.356667722521379
                }
        ]
    }
}

```

### RSIの算出ロジックについて

### 一本目のRSIに関しては、

```maths
\begin{eqnarray}
4a &=& ((a+a)+a)+a \\
&=& (a+a)+(a+a)
\end{eqnarray}
```
````