ZaifBotのインストール方法です。

### 想定環境

* python 3.4, 3.5, 3.6
* OSX, Windows, Linuxの64bit版

## pipを使用してインストールする

1. 仮想環境を作成する

```bash
$ python -m venv zaifbot
```

2. 仮想環境をアクティベートする

```bash
$ cd zaifbot
$ source bin/activate
```

※ 環境によって多少異なります。必ずしも上記の通りである必要はありません。

3. ZaifBotのインストール

```bash
$ pip install zaifbot
```

## GitHubからクローンする

1. 仮想環境を作成する

```bash
$ python -m venv zaifbot
```

2. 仮想環境をアクティベートする

```bash
$ cd zaifbot
$ source bin/activate
```

3. ZaifBotをクローンする

```bash
$ git@github.com:techbureau/zaifbot.git
```

4. Setup.pyでインストール

```bash
$ python setup.py install
```

何か分からないことや、バグがあれば教えていただけると幸いです。