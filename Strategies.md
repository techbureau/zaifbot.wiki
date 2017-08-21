## Strategies　リソース

起動中の`Strategy`オブジェクトを操作します。  
エンドポイントは`/strategies`です。(ローカルだと、`localhost:5000/strategies`)

## メソッド一覧

### GET `/` (index)

ストラテジ一覧を返します。

```javascripts
{
  "strategies": [
    {
      "id_": "6aac4b07ce3046d59ffc3ee7effbede0", 
      "name": "4", 
      "started": "2017-08-21 18:23:44", 
      "status": "running", 
      "currency_pair": "zaif_jpy", 
      "action": "bid", 
      "amount": 0.1, 
      "entry_rule": "buy under 0.2", 
      "exit_rule": "sell upper 0.3", 
      "position": false, 
      "trade_count": 0, 
      "profit": 0
    }, 
    {
      "id_": "9a0496ec9fed4394819b47a208628be8", 
      "name": "5", 
      "started": "2017-08-21 18:23:44", 
      "status": "running", 
      "currency_pair": "zaif_jpy", 
      "action": "bid", 
      "amount": 0.1, 
      "entry_rule": "buy under 0.2", 
      "exit_rule": "sell upper 0.3", 
      "position": false, 
      "trade_count": 0, 
      "profit": 0
    }, 
  ], 
  "total_trades": 0, 
  "total_profit": 0
}
```

### GET `/:id` (show)

idで指定したstrategiesの情報を取得します。

```javascripts
{
  "id_": "6aac4b07ce3046d59ffc3ee7effbede0", 
  "name": "4", 
  "started": "2017-08-21 18:23:44", 
  "status": "running", 
  "currency_pair": "zaif_jpy", 
  "action": "bid", 
  "amount": 0.1, 
  "entry_rule": "buy under 0.2", 
  "exit_rule": "sell upper 0.3", 
  "position": false, 
  "trade_count": 0, 
  "profit": 0
}
```

### PATCH `/:id` (stop)

idで指定したStrategyを停止させます。　　
成功すれば204が返ってきます。

※**停止したStrategyもindexには含まれたままです。**

### DELETE `/:id` (remove)

idで指定したStrategyをStrategyリストから削除します。
成功すれば204が返ってきます。

停止していないStrategyを指定した場合は、409が返ります。

### PUT `/:id/suspend` (suspend)

idで指定したStrategyを一時停止します。

### DELETE `/:id/suspend` (restart)

idで指定したStrategyを再開します。  
既に動いているStrategyを指定しても何も起きません。