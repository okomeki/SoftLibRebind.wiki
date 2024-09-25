Welcome to the SoftLibRebind wiki!

## はじめ

SoftlibRebind はJSONをはじめとしたデータ構造の相互変換を行うものです。JDBCやJakarta JSON-Bindっぽいものを相互に繋げられないかなという構造。

元はSoftlibJSONを作っていて複数の組み合わせが必要になったので、JSONから分離したついでにより多くの[[データ記述言語]]と相互変換可能にすればいいんじゃないということで進めています。

### データ記述言語

文字列、数値(整数型、浮動小数点形)、配列、List, Map, Set のような構造を持っているもの全般が対象です。Parserなどは別途用意が必要かもしれません。

プラグイン的に追加できる構造になっているので現在のJDBCと同じようにSoftLibRebindの本体は触らずにデータ記述言語などの型を別のライブラリで後から追加することができます。データ記述言語に限らずJDBCなどでもいいかもしれません。

ストリーム型?

XMLでいうところのSAX的な入力には対応していません。現状はXMLでいうところのDOMっぽいものとして処理しています。

## 現在対応中/対応済みのもの

* Java (SoftLibRebind)
  * プリミティブ型
    * 整数型、浮動小数点型
  * class型
    * BigInteger
    * String など
  * 配列
  * Collection List Map Set
  * class構造
* JSON (SoftLibJSON / SoftLibJakartaJSON)
  * Java JSON-P / Jakarta JSON-P
  * Java JSON-B / Jakarta JSON-B
* ASN.1 (SoftLibASN1)
  * X.690 DER
  + XML (独自)
* CBOR (SoftLibYAML)

## 対応予定のもの

* TOML (SoftLibYAML)
* YAML (SoftLibYAML)
* ASN.1
  * XER, JER など

たとえば、JavaとJSONの変換はもちろん、ASN.1からCBORの変換なども可能です。

ASN.1ではX.509の証明書などがJavaのclassやJSONなどで気軽に構築できたりするようになります。

docker compose など YAML対応も進めたいところ

