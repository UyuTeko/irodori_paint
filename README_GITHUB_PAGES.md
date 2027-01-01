# GitHub Pages への公開手順（`docs` フォルダ）

この `docs` フォルダは、GitHub Pages にそのままアップロードして公開できる静的ファイル一式（相対パス `./assets/...` 対応済み）です。

## 公開方法（おすすめ：リポジトリの `/docs` をそのまま使う）

1. このプロジェクト（または `docs` フォルダ）を GitHub リポジトリへアップロード（Push）します。
2. GitHub リポジトリの **Settings** → **Pages** を開きます。
3. **Build and deployment** の **Source** で **Deploy from a branch** を選び、Branch に `main`、Folder に **`/docs`** を選択して **Save** をクリックします。
4. 数十秒〜1分ほどで公開 URL が表示され、そのままブラウザで「いろどりペイント」が動きます。

## `docs` フォルダの中身だけを別リポジトリに上げる場合

`docs` フォルダの中身（`index.html`、`assets/`、`.nojekyll`）をそのままリポジトリのルートにアップロードし、GitHub Pages の Folder を **`/ (root)`** に設定してください。

## 再ビルド方法

コードを変更したあと `docs` フォルダを最新化するには、プロジェクトルートで以下を実行します：

```bash
npm run build:gh-pages
```
