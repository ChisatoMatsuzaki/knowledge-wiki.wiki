# Chrome実行時のポート指定

The date this article was written : 2021/06/21

## 環境

Android Studio 4.2.1

## 設定のしかた

Android Studioで**Edit Configurations** ダイアログを開く。

![29057a6cc0135f2220e7c1aa41d125e0](https://github.com/ChisatoMatsuzaki/knowledge-wiki/assets/8158750/53419481-2012-469e-8e0f-122287f2d277)

**Additional run args** に `--web-port xxxxx(ポート番号)` を設定する。

<img src=https://github.com/ChisatoMatsuzaki/knowledge-wiki/assets/8158750/9b24b48e-24f2-416d-9b94-8b7a12b31fc5 width=600>

この設定をしなくても、Chromeで実行した時に自動でポートが割当たるよ。