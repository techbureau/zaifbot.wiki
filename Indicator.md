## Indicatorクラス

テクニカル指標を表現するためのクラスです。  
Indicatorを継承したクラス全て、`request_data` メソッドを共通して持ちます。  
`request_data` メソッドは内部的にTA-Libの[Abstract API](https://github.com/mrjbq7/ta-lib#abstract-api)を利用して各指標を計算します。


具体的な実装に関しては各サブクラスをご確認ください。


