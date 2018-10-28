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

詳細はこちら→　https://github.com/GitbookIO/plugin-katex　を参照