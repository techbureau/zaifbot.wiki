```python
from zaifbot.indicators import RSI
import time
rsi = RSI(currency_pair='btc_jpy', period='4h', length=14)
now = int(time.time())
rsi = rsi.request_data(count=3, to_epoch_time=now)
print(rsi)

# [{'time': 1498734000, 'rsi': 49.529490841875315}, 
#  {'time': 1498748400, 'rsi': 50.38249907869823}, 
#                       .....
#  {'time': 1498762800, 'rsi': 45.56768923785013}]
```