# Widget Keyの種類

The date this article was written : 2021/06/12

いまのところUniqueKeyとValueKeyしか使ったことないけれど、他にも種類があるのでメモ。

### **Key class**

ここに、どんなときにKeyを使うのか？という公式のYoutube動画リンクがあります。

[Key class - foundation library - Dart API](https://api.flutter.dev/flutter/foundation/Key-class.html)

- **[Key](https://api.flutter.dev/flutter/foundation/Key-class.html)**
    - **[GlobalKey](https://api.flutter.dev/flutter/widgets/GlobalKey-class.html)**  
    アプリ全体で一意のキー。BuildContextなどの要素に関連付けられている他オブジェクトへのアクセスを提供する。  
    StatefulWidgetの場合は、Stateへのアクセスも提供する。
        - **[GlobalObjectKey](https://api.flutter.dev/flutter/widgets/GlobalObjectKey-class.html)**  
        A key that takes its identity from the object used as its value.
        - **[LabeledGlobalKey](https://api.flutter.dev/flutter/widgets/LabeledGlobalKey-class.html)**  
        デバッグラベル付きのグローバルキー
    - **[LocalKey](https://api.flutter.dev/flutter/foundation/LocalKey-class.html)**  
    同じ親を持つ要素内で一意のキー
        - **[ObjectKey](https://api.flutter.dev/flutter/widgets/ObjectKey-class.html)**  
        A key that takes its identity from the object used as its value.
        - **[UniqueKey](https://api.flutter.dev/flutter/widgets/UniqueKey-class.html)**  
        A key that is only equal to itself.
        - **[ValueKey](https://api.flutter.dev/flutter/foundation/ValueKey-class.html)**  
        特定の値を使用して識別するキー

（私の語彙のせいで）訳が微妙になっちゃうものは、原文を引用しときます…

ValueKeyはそこそこ使うかも。  
UniqueKeyは、ランダムに発生 → 消滅のアニメーション作った時に使いました。