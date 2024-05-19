# flutterfire-cliを使用してgoogle Analyticsを組み込む　（作業中）

The date this article was written : 2023/11/4

## 【前提条件】

作業した時点でのツールなどのバージョンです。

- ruby 3.2.2 (2.6.10p210 では動作しなかった)
- gem で xcodeproj がインストールされていること
    - インストールされていない場合にはターミナルで *gem install xcodeproj --user-install* を実行しておく
- Android Studio Giraffe | 2022.3.1 Patch 2
- Flutter 3.13.8  ( required 3.7.0)
- Dart 3.1.4
- DevTools 2.25.0
- flutterfire-cli 12.2.1
- M1 MacBook Air  ( macOS : 13.5.2 )

## 【作業手順】

## １．Firebaseプロジェクトを準備する

既にプロジェクト作成済みの方は[２](#%EF%BC%92%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E3%81%AB%E3%82%A2%E3%83%97%E3%83%AA%E3%82%92%E8%BF%BD%E5%8A%A0%E3%81%99%E3%82%8B)へ。

### Firebase プロジェクトの作り方

Firebaseにログインし、「プロジェクトを追加」を選択する。

<img src="https://github.com/ChisatoMatsuzaki/knowledge-wiki/assets/8158750/d72203dd-3049-4ece-8dcd-44fd58dc521a" width=50%>

　  
**手順 1/3**  
プロジェクトの名前を入力して「続行」を選択します。

<img src="https://github.com/ChisatoMatsuzaki/knowledge-wiki/assets/8158750/0bbbba31-04ca-4bd8-b044-1bc0c517cc5b" width=50%>

　  
**手順 2/3**  
赤枠のswitshをONにしてアナリティクスを有効にします。

<img src="https://github.com/ChisatoMatsuzaki/knowledge-wiki/assets/8158750/66e50ea0-1e57-44b6-a7b6-ee6412db9ee3" width=50%>

　  
**手順 3/3**  
アカウントを選択のドロップダウンからgoogle アナリティクスアカウントを選択します。  
よくわからなければプロジェクト名と同じものを新規作成しするとよいでしょう。

<img src="https://github.com/ChisatoMatsuzaki/knowledge-wiki/assets/8158750/5821a1ef-0482-46b7-badf-f0cbd632e508" width=50%>

「プロジェクトを作成」を選択したら、「新しいプロジェクトの準備ができました」と表示されるまで待ちます。

<img src="https://github.com/ChisatoMatsuzaki/knowledge-wiki/assets/8158750/00833c3d-bf2a-4f43-a9bb-1cebedaa60ec" width=50%>

## ２．プロジェクトにアプリを追加する

赤枠のFlutterアイコンを選択します。

<img src="https://github.com/ChisatoMatsuzaki/knowledge-wiki/assets/8158750/897ba89f-04f5-4d8d-847a-8663dfcf6797" width=50%>

　  
**手順１**  
既にFirebase CLIをインストール済みで、Flutterプロジェクトも作成済みであれば何もせずに次のステップに進みます。  
まだの方は表示されている手順通りに作業を進めましょう。

<img src="https://github.com/ChisatoMatsuzaki/knowledge-wiki/assets/8158750/8a50402d-e38e-45c7-9fb3-8345571f675b" width=50%>

　  
**手順２**  
手順通りに進めます。

<img src="https://github.com/ChisatoMatsuzaki/knowledge-wiki/assets/8158750/21e679cf-1aa7-4b42-aa10-03c66c3bad93" width=50%>

### Flutter configure の手順詳細

ターミナルを開きFlutterプロジェクトのルートに移動してからFlutter configureを実行します。  
flutterfire configureコマンドを実行すると、ターミナルに以下のように表示されます。

<img src="https://github.com/ChisatoMatsuzaki/knowledge-wiki/assets/8158750/d7e7b79c-b395-42e8-b545-5e36b013d7f3" width=50%>

カーソルキーでプラットフォームを選んでスペースキーでチェックを ON / OFF します。Enterキーで決定します。

次にFirebaseの構成とビルドグレードプラグインを適用するために更新されるけど続けるかと聞いてきます。  
yes が選択されているので、そのままEnterキーを押しましょう。

<img src="https://github.com/ChisatoMatsuzaki/knowledge-wiki/assets/8158750/46184bd7-3c65-4f09-b3ff-153763d8872d" width=50%>

以下のような表示がされたら成功です。

<img src="https://github.com/ChisatoMatsuzaki/knowledge-wiki/assets/8158750/027c910f-4f11-4b61-b90d-80cb1843b2d9" width=50%>

　  
**注意**  
以下のような表示がされている場合には正常に終了していません。  
`gem install xcodeproj --user-install` を実行してから再度 flutter configure を実行しましょう。

<img src="https://github.com/ChisatoMatsuzaki/knowledge-wiki/assets/8158750/ee42fd6f-5ef3-4c95-b623-2279605e35c9" width=50%>

　  
**手順３**    
Flutter プロジェクトの pubspec.yaml に以下のプラグインを追加します。

[firebase_analytics | Flutter Package](https://pub.dev/packages/firebase_analytics)

[firebase_core | Flutter Package](https://pub.dev/packages/firebase_core)

```
dependencies:
  flutter:
    sdk: flutter
  cupertino_icons: ^1.0.2
  firebase_analytics: ^10.6.3
  firebase_core: ^2.21.0
  firebase_crashlytics: ^3.4.3
```

Crashlytics や Remote config なども利用するのであれば、このタイミングで一緒にプラグインを入れてしまうとよいでしょう。  
プラグイン名は「[Flutter プラグイン](https://firebase.google.com/docs/flutter/setup?hl=ja&platform=android#available-plugins)」リンクの先に一覧があります。

main.dart に firebase の初期化コードを追記します。

## 3．Firebaseプロジェクトでアプリが追加されているかを確認する
<img src="https://github.com/ChisatoMatsuzaki/knowledge-wiki/assets/8158750/89d3893b-249c-4f06-91ca-561d8a5e3dd3" width=50%>
