- https://qiita.com/MokeeeMokeee/items/4b33691b829aaf119bbf
などを参考に github io を作っておく

https://terasakisatoshi.github.io/　

- 編集専用のリポジトリを別に作る。
編集専用リポジトリはここでは今ここでみている`terasakisatoshi/mathematics`を指している。

ルートディレクトリに `docs` という名前のディレクトリを作っておく。
この変更をpushしてGitHubのリポジトリに反映。編集専用のリポジトリの `Settings` というところをクリックして
master docs/ をGitHub Pagesとするように指定する。この方法は

http://mizukami234.hateblo.jp/entry/github-pages-gitbook-katex-example　

などのインストラクションに従う。

- ベースを作る。

編集専用のリポジトリのルートディレクトリに次を作成する

```shell
$ touch README.md
$ touch SUMMARY.md
$ touch book.json
```

`SUMMARY.md` には次を書く

```
* [Home](README.md)
```

`book.json` には数式をKaTeXでレンダリングさせるために次を記述する

```
{
    "plugins": ["katex"]
}
```

`README.md` には好きなことを書けば良い。数式などももちろんかける。

詳細はこちら→　https://github.com/GitbookIO/plugin-katex　を参照

- npm を導入
npm を導入. NodeJSとか知っていれば導入方法はわかるはず。
https://nodejs.org/ja/
- gitbook を導入

ターミナルを開いて任意の場所で次を一回実行。
```
$ npm install -g gitbook-cli
```

編集用リポジトリのルートに移動して次を実行

```console
gitbook install
```

これは初回だけ行えば良い。`node_modules` というディレクトリができるが、これはバージョン管理対象外のオブジェクトができるので
`.gitignore` を編集して無視する。`node_modules`を追加すればOK

- ビルド
```console
$ gitbook build . docs 
```
これによって `docs/index.html` などが生成される。ブラウザで開いた結果が `githubio./mathematics`上のものとして反映される。
ただし、リモートにまだプッシュしていないのでインターネット上には反映されていない。あくまでも自分のPC上での話。

- push

docs の内容をプッシュする。

```
git add docs/*
git commit -m "blabla"
git push origin master
```

これによって`https://terasakisatoshi.github.io/mathematics/`のような結果を得る。
