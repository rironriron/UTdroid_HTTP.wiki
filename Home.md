# HTTP通信
* このサンプルコードでは、WebViewを用いたWebページの表示方法と、通信ライブラリを用いたHTTP通信の実装方法を紹介する
* WebViewを使用する場合、HTTP通信のみ／通信全体をライブラリに任せる場合で、コード量がどれだけ異なるかに注目

#### 確認すべきファイル
* manifests/AndroidManifest.xml
    * アプリの属性情報
* java/jp.ac.u_tokyo.t.utdroid_http/MainActivity.java
    * ロジック
* res/layout/activity_main.xml
    * 画面レイアウト
* res/values/strings.xml
    * 文字列の定義
* libs/android-query.jar
    * jar形式のライブラリ
* build.gradle
    * Gradleのビルド設定


## ライブラリの導入方法

#### Gradleを使う場合
* Gradleとは、Java環境におけるビルドシステム
* 所定のフォーマットで使いたいライブラリ名を記述しておくと、自動的に最新版を取得してコンパイルしてくれる
* 導入手順
    * 使いたいライブラリのGroupId、ArtifactId、バージョン名を調べる
    * 左ペインの「1:Project」の表示モードを「Android」から「Project」に切り替える
    <img src="https://raw.github.com/wiki/rironriron/UTdroid_HTTP/Project-Pane.png" width="400px">
*
    * app/build.gradleを開いて、dependenciesの{ }内に以下のフォーマットで追記する
```
    compile '[GroupId]:[ArtifactId]:[バージョン名]'
```
*
    * 例）ApacheのHTTP Clientを追加する場合
```
    compile 'org.jbundle.util.osgi.wrapped:org.jbundle.util.osgi.wrapped.org.apache.http.client:4.1.2'
```

#### jarファイルを直接入れる場合
* JAR（Java ARchive）とは、コンパイル済みのJavaバイトコードを配布するためのファイル形式で、ライブラリの配布によく使われる。
* 導入手順
    * 左ペインの「1:Project」の表示モードを「Android」から「Project」に切り替える
    * app/libsディレクトリにjarファイルを投入する
    * 上部メニュー →「Tools」→「Android」→「Sync Project with Gradle Files」を選択


## WebView
* ブラウザのようにWebページを表示するためのView
* URLを指定するだけで、HTTP通信からレンダリングまで面倒を見てくれる
* Android OSに付属の(標準)ブラウザと同等の挙動をする
    * Google Chromeベースではない
* JavaScriptやピンチ操作の利用可否、BASIC認証、DIGEST認証、User-Agentなどを設定できる

* WebViewClientを介してイベントトリガーを仕掛けられる
    * shouldOverrideUrlLoading（ページを読み込もうとする直前）
    * onPageStarted（ページを読み込み始めた時）
    * onPageFinished（ページを読み込み終わった時）
    * onReceivedError（通信エラーが発生した時）
    * onReceivedHttpAuthRequest（BASIC認証やDIGEST認証を要求された時）

* ガワネイティブ（コンテンツの大部分がWebページとして実装されている）アプリを作る際には、shouldOverrideUrlLoadingが有用

## AsyncTaskの使い方
* [マルチスレッド処理の講義資料](https://github.com/rironriron/UTdroid_MultiThread/wiki)を参照

***

[トップに戻る](https://github.com/rironriron/UTdroid_Lecture/wiki)