# Makotsu Shift 公開用一式

## 重要
このZIPを展開し、**中のファイルをそのままGitHubリポジトリ直下へ置いてください**。
ZIPファイルそのものをアップロードするのではなく、展開後の6ファイルをアップロードします。

## GitHub Pagesで公開

1. GitHubで新しいリポジトリを作成します。
2. 次のファイルをリポジトリ直下へアップロードします。
   - `index.html`
   - `manifest.webmanifest`
   - `service-worker.js`
   - `icon-180.png`
   - `icon-192.png`
   - `icon-512.png`
3. リポジトリの `Settings` → `Pages` を開きます。
4. `Build and deployment` のSourceを `Deploy from a branch` にします。
5. Branchを `main`、フォルダを `/(root)` にして保存します。
6. 発行された `https://ユーザー名.github.io/リポジトリ名/` をSafariで開きます。

## iPhoneでの確認順

1. ChatGPT内ブラウザではなくSafariでURLを開きます。
2. 「カメラで撮る」を押します。
3. Safariからカメラ利用を聞かれたら許可します。
4. 撮影後、画像プレビューが表示されることを確認します。
5. 「写真から選ぶ」でも写真ライブラリの画像が表示されるか確認します。
6. OCRを実行し、候補を修正してから台帳へ確定します。

## 注意
- OCRは外部CDNからTesseract.jsと日本語学習データを読み込むため、初回はインターネット接続が必要です。
- 希望台帳はブラウザのlocalStorageに保存されます。同じURL・同じブラウザで利用してください。
- Safariの「サイト越えトラッキングを防ぐ」やコンテンツブロッカーがOCR CDNを止める場合があります。
- カメラ・写真選択が動いても、手書きOCR精度は画像品質に依存します。台帳確定前に必ず人の目で確認してください。
