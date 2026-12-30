# unslop-ai-app

AIエージェントのアプリやWebアプリの画面を「AIが作った感じ」にしないためのスキルです。Claude Code や Codex など、スキルに対応したAIエージェントで使えます。

AIに画面を作らせると、頼んでいない要素が増え、片側だけ色の付いたカードや絵文字のアイコンが並び、見出しが宣伝文になることが多いです。作者の [@minorun365](https://x.com/minorun365) がエージェントのアプリやデモアプリを作りながらAIに何度も出してきた指示を、日本語の画面向けにまとめました。

考え中やツール実行中の表示、ログイン画面、人前で操作する画面など、AIエージェントのチャット画面に固有の作法が中心です。`app-ui-design`、`mobile-web-check`、検査スクリプトはエージェント以外のWebアプリにも使えます。日本語の組版や画面の文言、iPhone での確認方法も扱っています。

<picture>
  <source media="(max-width: 767px)" srcset="examples/preview-mobile.png">
  <img src="examples/preview.png" alt="AIに任せたままの画面と、このスキルを読ませた画面の比較">
</picture>

## ファイル構成

| 場所 | 内容 |
|---|---|
| `skills/app-ui-design` | 情報の引き算、AIらしく見える定番の型と直し方、画面の文言、色とコントラスト、日本語の組版、余白、動き、出す前の確認。画面のソースからAIらしく見える書き方を検出する検査スクリプト `scripts/check-ui.mjs` も入っている |
| `skills/agent-app-ui` | 応答のMarkdown表示、考え中やツール実行中の状態表示、ログイン画面、人前で操作する画面、作業の横で動く補助ツールなど、エージェントとチャットの画面向けの内容 |
| `skills/mobile-web-check` | スマホでも使う画面を iOS Simulator で確認する手順と、iOS Safari・ホーム画面Webアプリ・アプリ内ブラウザの罠 |
| `examples/` | `after` が見本の画面、`before` は検査が反応するかを確認するための、わざと崩した画面 |

## 頼み方の例

- 「このダッシュボード、なんかAIっぽいので直して」
- 「社内の問い合わせに答えるチャットアプリを作って」
- 「スマホで開くと崩れてる気がする。見てみて」
- 「人に見せる前に、この画面をひと通りチェックして」

スキルの名前や検査スクリプトの使い方は覚えなくても、画面を作る、直す、見てほしいといった普段の言葉で頼めば、考え中の表示、検査スクリプトの実行、iPhone での表示確認までAIエージェントが自分で進めます。

## インストール

使っているAIエージェントに、このURLを渡して頼みます。

> https://github.com/minorun365/unslop-ai-app のスキルを入れて

自分で入れるときは、次のコマンドを実行します。Node.js 22.20 以降が必要です。

```bash
npx skills add minorun365/unslop-ai-app -g
```

入れ終わったら、新しいセッションを始めると使えるようになります。新しいバージョンが出たときは「unslop-ai-app を最新にして」と頼むか、同じコマンドをもう一度実行すると更新できます。

### インストールを頼まれたAIエージェントへ

1. `npx -y skills add minorun365/unslop-ai-app -g -y -s '*'` を実行する。最新にするよう頼まれたときも同じ
2. Node.js が無いか古くて実行できないときは、リポジトリを `git clone` し、`skills/` の `app-ui-design`、`agent-app-ui`、`mobile-web-check` の3つを自分のスキルのフォルダへコピーする。Claude Code は `~/.claude/skills/`、Codex や Gemini CLI は `~/.agents/skills/` に入れる。同じ名前があれば上書きする
3. Node.js 18 以上が入っているか確認する。検査スクリプトはこれだけで動く。iOS の確認には Xcode（iOS Simulator）が要る
4. 以前のバージョンで使っていた `~/.claude/skill-repos/unslop-ai-app` があれば、不要になったことをユーザーに伝え、了承を得てから消す
5. 結果は、何が使えるようになったかと頼み方の例を、コマンドを見せずに平易な言葉で伝える

画面を検査するときは、`app-ui-design` のフォルダで次のように打つ。指摘が0件なら終了コード0で終わる。意図して残す行には `check-ui-ignore` と書くと対象から外れる。

```bash
node scripts/check-ui.mjs <画面のソース>
```

## 参考にしたもの

`app-ui-design` の「AIらしく見える定番の型」と検品の項目の一部は、Damir Sokolovsky さんの [unslop](https://github.com/heydamir/unslop)（CC BY 4.0）を参考に、日本語の画面向けに書き直しました。リポジトリ名は unslop にちなんでいますが、unslop の作者とは別の人が作ったスキル集です。

## License

Apache License 2.0. Copyright 2026 Minoru Onda
