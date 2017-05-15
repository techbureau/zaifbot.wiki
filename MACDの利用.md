## get_macd メソッド

### 使い方

※はじめにinit_databaseコマンドでデータベースを初期化しておいてください。

#### インポート

```python 
from zaifbot.modules.indicators.macd import get_macd
import time
```

#### 実行

```python 
now = int(time.time())
get_macd('btc_jpy', period='1d', count=5, short=12, long=26, signal=9, to_epoch_time=now)
```

|引数|説明|デフォルト値|
|:--:|:--:|:--:|
|currency_pair|取得したい通貨ペア|なし|
|period|EMAを取得する間隔|'1d'|
|count|EMAを取得する件数|5|
|short|短期のEMA算出に使う期間|12|
|long|長期のEMA算出に使う期間|26|
|signal|シグナル算出時に使う期間|9|
|to_epoch_time|終了タイムスタンプ|カレントタイム(int(time.time()))|
