## zaifbotメソッド

Botの核です。Flaskアプリのラッパーでもあります。

## 初期化

```python
from zaifbot import zaifbot

bot = zaifbot(__name__)
```
Flaskのラッパーなので、引数に名前を取ります。  
何もなければ、`__name__`を指定しておけば良いと思います。

## Strategyを登録する

```python
bot.register_strategies(strategy1, strategy2, strategy3, ....)
```
Botにストラテジを登録します。  
1つ以上のストラテジを引数に指定してください。

## Botを起動

```python
bot.start(sec_wait=10)
```

登録したストラテジごとにスレッドを作って、botをスタートさせます。  
また、botを起動中はflaskのサーバーが起動して、ストラテジの情報を取得することができます。  
デフォルトだと`localhost:5000/strategies`です。

sec_waitは売買条件チェックの間隔です。上記だと、10秒ごとに売買条件を判定します。

