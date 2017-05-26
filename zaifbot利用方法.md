*zaifbotはPython3で書かれています、python2には非対応です。  
### 1. pipコマンドを実行し、モジュールをダウンロードして下さい。
```shell
$ source venv/bin/activate
$ (venv)pip install zaifbot
```

#### データベースの初期化
```shell
$ (venv)init_database
```

### 2. クラスをインポートし、下記例の用に使用してください
```python
from zaifbot.moving_average import get_sma

# get_sma(取得する通貨ペア, 取得する間隔, 取得する件数, 終了タイムスタンプ, SMA算出に用いる期間)
sma = get_sma('btc_jpy', '1d', 5, 1488207600, 5)
print(sma)
>>>{
        'success': 1, 
        'return': {
            'sma': [
                {'time_stamp': 1488034800, 'close': 134160.0, 'moving_average': 133485.0, 'closed': True}
            ]
        }
    }
```