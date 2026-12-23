# tsutawaru（つたわる）

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![GitHub release](https://img.shields.io/github/v/release/kemii279/tsutawaru)](https://github.com/kemii279/tsutawaru/releases)

**文章をわかりやすくするスキルです。** スキルとは、AIに渡す作業の手順書です。

一度入れたら、AIに「わかりやすく説明して」と頼むだけで使えます。

このREADMEは、スキル「tsutawaru」を使用して作成しました。

## どう変わる？

インターネットの安全のしくみ「HTTPS」を、プログラミングを知らない人に説明する例です。

**Before**

> HTTPS はとても大切な技術です。HTTPS は、TLS によるハンドシェイクで公開鍵暗号を使って共通鍵を交換し、以後の通信を共通鍵暗号で暗号化することで盗聴を防ぎます。

**After（冒頭）**

> ブラウザからサーバーまでのデータは、途中でいくつもの機械を経由して届きます。経由する機械は、通るデータを覗き見できます。
>
> HTTPS は、データを暗号にしてから送る仕組みです。暗号にしたデータは、同じ鍵を持つ相手にしか元に戻せません。

知らない言葉を並べるのをやめて、知っている言葉だけで一歩ずつ進む形にしました。

この例は、スキルに付けている解説用のものです。AIの出力をそのまま載せたものではありません。

## 入れる前に

- **料金**：スキルは無料です。AIの利用料は、お使いのサービスによります。
- **中身**：文章のファイルだけです。プログラムは入っていません。
- **やめたいとき**：いつでも消せます。[消し方](#消したいときは)

## 入れ方

| いつも使っているもの | 入れ方 |
|---|---|
| ブラウザやアプリの Claude | [A. ファイルを登録する](#a-ファイルを登録する) |
| Claude Code や Codex など、パソコンを操作できるAI | [B. AIに頼む](#b-aiに頼む)（自分で打つなら [C. コマンドを1行打つ](#c-コマンドを1行打つ)） |

### A. ファイルを登録する

1. [tsutawaru.zip](https://github.com/kemii279/tsutawaru/releases/latest/download/tsutawaru.zip) をダウンロードします。解凍はしません。
2. パソコンのブラウザで [claude.ai/plugins](https://claude.ai/plugins) を開きます。
3. 「Add」→「Upload plugin」を選び、ダウンロードしたファイルを登録します。

画面が違うときは、[claude.ai/customize/skills](https://claude.ai/customize/skills) を開き、「+」→「Create skill」→「Upload a skill」を選びます。

登録できないときは、設定の「Capabilities」で「Code execution and file creation」がオンかを確かめてください。スキルを使うのに必要な設定です。会社やチームの契約では、管理者が登録を止めていることがあります。

### B. AIに頼む

次の文をコピーして、いつものAIに送ります。

```text
「tsutawaru」というスキルを入れて。
コマンドは npx skills add kemii279/tsutawaru -g -y です。
うまくいかないときは https://github.com/kemii279/tsutawaru のREADMEを見て、原因と直し方を教えて。
終わったら、入れた場所を教えて。
```

AIが実行の許可を求めてきたら、コマンドが上と同じことを確かめて許可します。

入れたあとにスキルが使われないときは、新しい会話を開いてください。

### C. コマンドを1行打つ

[Node.js](https://nodejs.org/) が入ったパソコンのターミナル（文字で命令を打つ画面）で実行します。

```bash
npx skills add kemii279/tsutawaru -g
```

どのAIに入れるかを聞かれたら、使っているものを選びます。

Windowsで「スクリプトの実行が無効」（running scripts is disabled）というエラーが出たら、`npx` を `npx.cmd` に変えて実行してください。更新や削除のときも同じです。

## 使い方

まず、気になっていることを1つ、こう頼んでみてください。

```text
HTTPSのしくみを、わかりやすく説明して
```

人に送る文章にも使えます。

```text
この手順書、読んでも動けないと言われた。直して
```

- **もっと合わせたいとき**：「読むのは新入社員で、今日中に設定を終えてほしい」のように、誰が読んで何をするかを添えます。
- **スキルが使われないとき**：「tsutawaru で書いて」と名前を入れて頼みます。

---

ここまでで使い始められます。この先は、気になるところだけ読んでください。

## どうしてわかりやすくなる？

文章が伝わらない原因を3つに分けて、1つずつ取り除くからです。

| 伝わらない原因 | スキルがすること |
|---|---|
| 知らない言葉や理屈が一度に出てくる | 一文ごとに増える新しいことを数え、多すぎる所から分ける |
| 「状況に応じて選ぶ」のように、判断が読み手に残る | おすすめを1つ決めるか、「XならA、違えばB」の形にする |
| 失敗や戻し方が書かれておらず、不安で手が止まる | 起きることと戻し方を書く。本当のリスクは隠さない |

書く前に、読み手が何を知っていて、何をしたいかを推定します。決まらないときは、AIが短く質問します。

読み手のためにならない行動へ誘導することは、スキルの規則で禁じています。

このスキルは、一文を読むごとに増える新しいことを、1つまでにすることを目指します。その直し方を、2つの例で見られます。HTTPSやGitを知らなくても読めます。

- [例1：難しい説明を、一歩ずつ読める形に直す](./skills/tsutawaru/references/example.md)（題材はHTTPS）
- [例2：読んだ人が、迷わず動ける形に直す](./skills/tsutawaru/references/example-action.md)（題材はGit）

## できないことは？

- **事実の保証**：大事な数字や手順は、ご自身で確かめてください。
- **読み手の完全な把握**：推定が外れたら「〇〇は知っている」「〇〇がわからない」と伝えると、そこを直します。
- **効果の証明**：どれだけわかりやすくなるかを、数で測る検証はまだしていません。
- **日本語以外の文章**：試していません。
- **言い回しの推敲や図の作成**：別のスキルの役目です。説明文に出てくる `yomiyasu` と `intentional-design` がそれで、入っていなくても使えます。

## 消したいときは？

- **Aで入れた場合**：[claude.ai/customize/skills/yours](https://claude.ai/customize/skills/yours) でスキルを開き、右上のスイッチをオフにします。完全に消すなら、続けて「...」→「Delete」を選びます。
- **BかCで入れた場合**：AIに「tsutawaruスキルを消して」と頼むか、次を実行します。

```bash
npx skills remove tsutawaru -g
```

## 新しい版にするには？

- **Aで入れた場合**：新しい tsutawaru.zip を登録し直します。
- **BかCで入れた場合**：AIに「tsutawaruスキルを新しい版にして」と頼むか、次を実行します。

```bash
npx skills update tsutawaru -g
```

変更の記録は [CHANGELOG.md](./CHANGELOG.md) にあります。

## Claude Code のプラグインとして入れるには？

入力欄で、1行ずつ実行します。

```text
/plugin marketplace add kemii279/tsutawaru
```

```text
/plugin install tsutawaru@tsutawaru
```

この入れ方では、スキルの名前が `tsutawaru:tsutawaru` になります。

## ライセンスと謝辞

[MIT License](./LICENSE) です。著作権表示とライセンス文を残せば、自由に改変や再配布ができます。

リポジトリの構成は [nanaism/yomiyasu](https://github.com/nanaism/yomiyasu) を参考にしました。AIが書いた日本語の言い回しを整えるスキルです。

不具合や提案は [Issues](https://github.com/kemii279/tsutawaru/issues) へお願いします。
