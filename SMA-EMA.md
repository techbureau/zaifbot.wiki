# SMA, EMA取得

## インポート

```python
from zaifbot.indicators import EMA, SMA

ema = EMA(currency_pair='btc_jpy', period='1d', length=14)
sma = SMA(currency_pair='btc_jpy', period='1d', length=14)
```
## データの取得

```python
import time
now = int(time.time())
ema.request_data(count=100, to_epoch_time=now)
# =>
#　[{'time': 1498316400, 'ema': 295625.0},
# 　{'time': 1498402800, 'ema': 294275.6666666667},
# 　{'time': 1498489200, 'ema': 290782.2444444445}, 
#                    ...
#　 {'time': 1498575600, 'ema': 290194.61185185186}]
```
※smaについても同様です。