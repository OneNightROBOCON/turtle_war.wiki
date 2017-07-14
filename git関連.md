## git関連
### gitってなに?
gitに関してわかりやすい解説サイト。完全初心者の方はサラッと入門編あたりをみておくことをおすすめします。
<http://www.backlog.jp/git-guide/>

### forkってなに?
他人のリポジトリをコピーして自分のものにすることです。コピーしてるので何をやっても本家に迷惑をかけることはありません。好きにいじって大丈夫です。

いい感じの改造ができたら、本家に献上して取り込んでもらったりします。これを俗にプルリクエストと言います。「プル(取り込む)リクエスト(してください)→変更を取り込んでくださいお願いします。」という意味。そのため、取り込むかどうかは本家が決めます。ここがだめだから修正したら取り込むよっていうパターンもあります。話がそれました。ロボコンではプルリクエストは使いません忘れてください。

### 今回のロボコンで使うGit操作　How To
- 1. githubで https://github.com/OneNightROBOCON/turtle_war/ を自分のリポジトリとしてforkします。
 `ブラウザでアクセスしてforkボタンをクリック`
- 2. forkした自分のリポジトリをcloneします。
　　` git clone　https://github.com/{YOUR_GIT_NAME}/turtle_war/`
- 3. 好きに変更したら変更を`add`して`commit`して`push`します。参照 → <http://www.backlog.jp/git-guide/>
- 4. (3.)を繰り返す。

### 本家の更新を取り込む
OneNightROBOCONのリポジトリが更新されたので、自分のforkしたリポジトリに更新を反映したい場合の話

参考になるページ
<https://tamulab.jp/merge-my-repository-from-fork-origin-in-github/>

同じファイルをいじっていた場合は競合するので、手動でマージする必要があります。
どうしてもうまくいかないときは、forkし直して自分の作ったファイルをコピーするのもありです。

### Fortしたリモート先の更新をローカルに反映
1.　リモートリポジトリにOneNightROBOCON/turtle_warを追加 <br>
2.　OneNightROBOCON/turtle_war から最新版をfetch(ダウンロードしてくること)<br>
3.　ローカルの最新版にfetchしたOneNightROBOCON/turtle_warの最新版をmerge(統合)<br>
※upstreamは何でもOK<br>
　↓
git remote add upstream git://github.com/OneNightROBOCON/turtle_war<br>
git fetch upstream<br>
git merge upstream/master<br>

参考ここ↓の説明がシンプルでわかりやすいです。<br>
http://qiita.com/xtetsuji/items/555a1ef19ed21ee42873