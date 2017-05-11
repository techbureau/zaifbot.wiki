※編集途中です。

[zaifApi](https://github.com/techbureau/zaifapi)のZaifPublicApi, ZaifTradeApiのラッパークラスになります。  
ですのでそちらの方も確認していただけると幸いです。

### 何のためのクラスか?

zaifapiに元々あったクラスに、apiリクエストの自動リトライ、例外処理等を加えたクラスになります。  
ですので、botを作成される方はこちらのクラスを使っていただけると良いかと思います。

## BotPublicApi

公開情報を取得するためのクラスです。

### 初期化

```python
from zaifbot.modules.api.wrapper import BotPublicApi

public_api = BotPublicApi()
```

### メソッド一覧

#### last_price

#### ticker

#### depth

#### currency_pairs

#### currencies

#### everything

## ZaifTradeApi

アカウント情報の取得や、取引を行うためのクラスです。

### 初期化

```python
from zaifbot.modules.api.wrapper import BotTradeApi
trade_api = BotTradeApi(api_key, api_secret)
```

### メソッド一覧
