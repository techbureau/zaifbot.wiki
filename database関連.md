## データベースセットアップコマンド

### init_database

トレード結果を保存するためのデータベースファイルを作成します。  
パスは`zaifbot/db/zaifbot.db`です。

```bash
$ init_database
```

----

※以下はv0.0.6以降で追加予定のコマンドです。

### clear_database

データベースファイルを削除します。

```bash
$ clear_database
```

### refresh_database

データベースファイルを削除したのち、再度初期化します。

```bash
$ refresh_database
```