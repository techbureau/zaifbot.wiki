2つやり方があります。

## .pyファイルに直接書く

```python
from zaifbot.config import set_keys

set_keys(key='your_key',
         secret='your_secret')
```

## 設定ファイルに書く

ホームディレクトリに`~/.zaifbot`を作成して、そこにkeyを設定します。

```
[api_keys]
key=your_key
secret=your_secret
```