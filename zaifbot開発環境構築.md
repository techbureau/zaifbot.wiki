## 1. pipのインストール

Python 2.7.9、Python 3.4以降のバージョンにはpipがデフォルトでインストールされているので、ここは飛ばしてください。  
### OS別インストール手順
* Windowsの場合  
  1. get-pip.pyをダウンロード
  2. ファイルをダウンロードしたディレクトリに移動し下記コマンドを実行。  
       ```shell
       $ sudo python get-pip.py
       ```
* Linuxの場合  
  下記コマンドを実行。
  ```shell 
  $ curl -kL https://bootstrap.pypa.io/get-pip.py | python
  ```
  aptを使ってインストールする場合
  ```shell
  $ sudo apt-get update
  $ sudo apt-get upgrade
  $ apt-get -y install python-pip
  ```
* MacOSの場合  
  下記コマンドを実行。  
  ```shell 
  $ curl -kL https://bootstrap.pypa.io/get-pip.py | python
  ```
### pipインストールの確認(pip のバージョン確認) 
下記コマンドを実行。
```shell
$ pip -V
```
結果として、下記のようなpipのバージョンが表示されたらインストールが完了しています。  
表示例：
```shell
$ pip 9.0.1 from /usr/local/lib/python3.5/site-packages (python 3.5)
```

## 2. 仮想環境作成
プロジェクトディレクトリを作成
```shell
$ mkdir pro_dir
```
プロジェクトディレクトリに行き、仮想環境を作成
```shell
$ cd pro_dir
$ python3.5 -m venv myenv
```
仮想環境 起動
```shell
$ source myenv/bin/activate
```

## 3. 関連APIをインストール
下記コマンドを実行。 
```shell
$ pip install zaifapi
```
## 4. githubから最新ソースをclone

下記コマンドを実行。 
```shell
$ git clone https://github.com/Akira-Taniguchi/zaifbot.git
```
以上でzaifbot開発環境構築は完了です。