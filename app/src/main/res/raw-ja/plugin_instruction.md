OpenCV プラグインは AutoJs6 の画像処理に必要な OpenCV 4.8.0 のネイティブランタイムを提供します. AutoJs6 の画像検索, 色検索, テンプレートマッチングなどの画像機能はこれに依存しています. プラグインを有効にすると AutoJs6 が必要に応じて自動で読み込むため, スクリプトを変更する必要はありません.

### はじめに

1. AutoJs6 のプラグインセンターで本プラグインが有効になっていることを確認します.
2. 以下の最初のスクリプトを実行し, OpenCV のバージョンが出力されればプラグインは動作しています.
3. その後は, 画像機能を使うスクリプトをいつもどおり作成して実行できます. 追加の設定は不要です.

### スクリプトでの使い方

次のスクリプトは OpenCV を読み込んでバージョンを出力し, プラグインが動作していることを確認できます:

```js
images.initOpenCvIfNeeded();
console.log("OpenCV version: " + org.opencv.core.Core.getVersionString());
```

画像機能の書き方はこれまでと同じです. 例えばスクリーンショットからボタンの位置を探します:

```js
let point = images.findPointByImage("./screen.png", "./button.png", { threshold: 0.9 });
console.log(point);
```

- OpenCV に依存する画像メソッドは OpenCV を自動で読み込むため, 先に `images.initOpenCvIfNeeded()` を呼び出す必要はありません.
- スクリプトから `org.opencv` パッケージの OpenCV Java クラス (例えば `org.opencv.core.Core` や `org.opencv.imgproc.Imgproc`) を直接使用することもできます. 使用する前に `images.initOpenCvIfNeeded()` を呼び出してください.

### 動作要件

- Android 7.0 以降, AutoJs6 6.8.0 以降.
- プラグインには画面もランチャーアイコンもなく, AutoJs6 がバックグラウンドで呼び出します. 追加の権限は不要です.

### よくある質問

**プラグインを更新しても古いバージョンが使われる理由**

OpenCV は一度読み込まれると AutoJs6 のプロセスに残るため, プラグインを更新しても使用中のバージョンは置き換わりません. AutoJs6 を完全に終了して再起動すると, 新しいバージョンが有効になります.

**複数のアーキテクチャ向けにアプリをパッケージ化する場合の要件**

AutoJs6 がアプリをパッケージ化するとき, OpenCV は本プラグインから提供されます. プラグインセンターがインストールするのはこの端末のアーキテクチャ向けの版で, そのアーキテクチャの OpenCV しか提供できません. 複数のアーキテクチャ向けにパッケージ化するには, プロジェクトホームページのリリースにある全アーキテクチャ入りの `universal` パッケージを代わりにインストールしてください.

画像機能の使い方は [AutoJs6 ドキュメント > 画像](https://supermonster003.github.io/AutoJs6-Documentation/#/image) を, その他の情報は [プロジェクトホームページ](https://github.com/SuperMonster003/AutoJs6-Plugin-OpenCV) を参照してください.
