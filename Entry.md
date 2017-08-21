## Entryクラス

エントリー条件を表現するクラスです。  
独自の条件を作成する場合は、このクラスを継承して作成します。

### インポート

```python
from zaifbot.rules import Entry
```

### 使い方

継承して独自のクラスを作成してください。

```python
class MyEntry(Entry):
    def __init__(self, currency_pair, amount, action, name):
        super().__init__(self, currency_pair, amount, action, name)
        
    def can_entry(self, *args, **kwargs):
        if 'some condition':
            return True
        return False
```

`Entry`を継承したクラスは、必ず`can_entry`メソッドを持たせてください。  
そして、can_entryメソッド内では、True, またはFalseを返すようにします。  
can_entryがTrueを返す時に、`Strategy`クラスがエントリーを実行するようになっています。

また、上記のように`__init__`で親クラスの`__init__`を呼び出してパラメータをセットしてください。

* currency_pair => 取引対象の通貨ペア
* amount => 取引量
* action => `'bid(買い)'`　or `'ask'(売り)`　かのどちらかです。

です。
