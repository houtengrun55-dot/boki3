# 簿記3級 学習スケジュール

スマホ・PCのブラウザで開ける学習管理サイトです。

## GitHub Pagesで公開する手順
1. GitHubで新しいリポジトリを作成する(例: `boki3-plan`)。Public推奨。
2. このフォルダの中身をそのリポジトリにpushする:
   ```
   git remote add origin https://github.com/【あなたのユーザー名】/boki3-plan.git
   git push -u origin main
   ```
3. GitHubのリポジトリ画面 → Settings → Pages で、
   Source を「Deploy from a branch」、Branch を `main` / `root` に設定して Save。
4. 数分後に `https://【あなたのユーザー名】.github.io/boki3-plan/` でアクセス可能になります。
5. スマホのブラウザでこのURLを開き、ホーム画面に追加すればアプリのように使えます。

## 注意
進捗・スケジュール・用語集はブラウザのlocalStorageに保存されます。
PCとスマホは別々の保存領域になるため、内容は自動では同期されません。
