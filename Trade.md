## Tradeクラス

トレードシステムがエントリー条件を満たした時に作成されるトレードの実体です。  
システムが内部的に生成するので、bot開発者が直接使うことはあまりないかと思います。

`Exit`クラス、`Stop`クラスのメソッドの引数には、この`Trade`オブジェクトが渡されますので、  
下記のプロパティ等を利用できます。

### プロパティ一覧

|プロパティ|意味|
|:-:|:-:|
|id_|Tradeのユニークなidです。1から始まる連番。|
|process_id|Strategyが起動されたときに与えられるid。|
|currency_pair|通貨ペア|
|entry_datetime|エントリー時のdatetime|
|entry_price|エントリー時の値段|
|amount|取引量|
|action|買い　or 売り|
|exit_price|イグジット時の値段|
|exit_datetime|イグジット時のdatetime|
|strategy_name|Strategyの名前|

プロパティのうち、値がないものは、`None`になっています。