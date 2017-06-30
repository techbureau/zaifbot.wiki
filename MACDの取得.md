```python
from zaifbot.indicators import MACD
import time
macd = MACD(currency_pair='btc_jpy', period='4h', short=9, long=26, signal=14)
now = int(time.time())
macd = macd.request_data(count=3, to_epoch_time=now)
print(macd)
# [{'macdhist': 3571.9217113599634, 'time': 1498734000, 'macd': -2996.3186785892467, 'macdsignal': -6568.24038994921},
#  {'macdhist': 3454.3157167203044, 'time': 1498748400, 'macd': -2582.4914860411664, 'macdsignal': -6036.807202761471}, 
#                                                    .....
#  {'macdhist': 2690.6810922438062, 'time': 1498762800, 'macd': -2932.1751732493867, 'macdsignal': -5622.856265493193}]
```