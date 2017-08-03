## SMA クラス

SMAを表現するクラスです。

### 初期化

通貨ペア、ピリオド、MA算出に使用する期間を指定します。

```python
sma = SMA(currency_pair='btc_jpy', period='1d', length=25)
```

### 使い方

#### request_data メソッド

##### count

取得したい数。  

##### to_epoch_time

取得したい末尾のタイムスタンプ。Noneにすると現在時刻になります。デフォルトはNoneです。

```python
data = sma .request_data(count=2, to_epoch_time=None)
```

戻り値
```python
[
    {'time': 1501599600000, 'sma': 280619.0}, 
    {'time': 1501686000000, 'sma': 281056.4}
]
```

#### is_increasing メソッド

直近2つのSMAの値を比較して、上昇していればTrueを返し、そうでなければFalseを返します。

```python
sma.is_increasing()
=> True or False
```

#### is_increasing メソッド

直近2つのSMAの値を比較して、下降していればTrueを返し、そうでなければFalseを返します。

```python
sma.is_decreasing()
=> True or False
```

## EMA クラス

EMAを表現するクラスです。  
メソッドはSMAと同じです。