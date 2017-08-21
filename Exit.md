## Exitクラス

イグジット条件を表現するクラスです。  
独自の条件を作成する場合は、このクラスを継承して作成します。

### インポート

```python
from zaifbot.rules import Exit
```

### 使い方

継承して独自のクラスを作成してください。

```python
class MyExit(Exit):
    def can_exit(self, trade):
        if 'some condition':
            return True
        return False

```

`Exit`を継承したクラスは、必ず`can_exit`メソッドを持たせてください。  
そして、can_exitメソッド内では、True, またはFalseを返すようにします。  
can_exitがTrueを返す時に、`Strategy`クラスがイグジットを実行するようになっています。

引数の`trade`には、エントリーした時に作成された`Trade`オブジェクトが入ってきます。  
`Trade`オブジェクトの情報を自由に使って、ロジックを組み立ててください。

`Trade`の詳細は[[Trade|Trade]]のページで確認してください。