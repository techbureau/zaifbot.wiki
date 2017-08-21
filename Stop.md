## Stopクラス

トレードを中止する条件を表現するクラスです。  
独自の条件を作成する場合は、このクラスを継承して作成します。

### インポート

```python
from zaifbot.rules import Stop
```

### 使い方

継承して独自のクラスを作成してください。

```python
class MyStop(Stop):
    def need_stop(self, trade):
        if 'some_condition':
            return True
        return False

```

`Stop`を継承したクラスは、必ず`need_stop`メソッドを持たせてください。  
そして、`need_stop`メソッド内では、True, またはFalseを返すようにします。  
`need_stop`がTrueを返す時に、トレードが中断されます。

引数の`trade`には、エントリーした時に作成された`Trade`オブジェクトが入ってきます。  
`Trade`オブジェクトの情報を自由に使って、ロジックを組み立ててください。

**※ `trade`はポジションがあるときは`Trade`オブジェクトが入り、  
ポジションがない時は、`None`が入ります。注意してください。** 

`Trade`の詳細は[[Trade|Trade]]のページで確認してください。