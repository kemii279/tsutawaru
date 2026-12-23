# tsutawaru（つたわる）

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![GitHub release](https://img.shields.io/github/v/release/kemii279/tsutawaru)](https://github.com/kemii279/tsutawaru/releases)

## これは何？

**tsutawaru** は、文章をわかりやすくするスキルです。AIが書く説明・手順・報告・提案を、読み手がつまずかずに読めて、次に何をすればよいかわかる文章にします。

入れたあとは、AIに「わかりやすく説明して」と頼むだけで使えます。Claude Code と、スキルに対応したAIで使うことを想定しています。

- すぐ入れたい → [インストール](#インストール)
- どう変わるか見たい → [Before → After](#before--after)

## 背景と課題

AIの説明は、文が自然でも伝わらないことがあります。よくある原因は次の3つです。

| 原因 | 読み手に起きること |
|---|---|
| 知らない言葉や、書かれていない理屈が一度に出てくる | 途中でついていけなくなる |
| 「状況に応じて選ぶ」のように、判断が読み手に残る | 読み終えても、何をすればよいか決められない |
| 失敗したときや、元に戻す方法が書かれていない | 不安で手が止まる |

## 考え方

このスキルは、説明を「読み手の頭の中を、一文ずつ動かしていくもの」として扱います。柱は3つです。

1. **一文ごとの段差を小さくする**
   文と文の間で、読み手が新しく受け取る量を測ります。一番大きい段差から順に下げます。
2. **読み手が何を知っていて、何をしたいかを先に推定する**
   依頼文や会話から読み取ります。決まらないときは短く質問します。
3. **読み終えたら動ける状態にする**
   残った判断は、おすすめか「XならA、そうでなければB」の規則に置き換えます。不安は、本当のリスクを隠さずに、起きることと戻し方を書いて消します。

読み手自身の目的に合わない行動へ誘導することは、スキルの規則で禁じています。

## Before → After

HTTPSの仕組みを、プログラミングを知らない人に説明する例です。スキルに付けている解説用の例で、AIの出力をそのまま載せたものではありません。

### Before

> HTTPS はとても大切な技術です。HTTPS は、TLS によるハンドシェイクで公開鍵暗号を使って共通鍵を交換し、以後の通信を共通鍵暗号で暗号化することで盗聴を防ぎます。

### After（冒頭）

> ブラウザからサーバーまでのデータは、途中でいくつもの機械を経由して届きます。経由する機械は、通るデータを覗き見できます。
>
> HTTPS は、データを暗号にしてから送る仕組みです。暗号にしたデータは、同じ鍵を持つ相手にしか元に戻せません。

### 変えたところ

- 「とても大切な技術です」は、読み手に何も渡さないので消しました。
- 知らない言葉が一文に5つ並んでいたので、知っている言葉だけで一歩ずつ進む形にしました。

続きと、各文の段差の測り方は [例：HTTPSの仕組み](./skills/tsutawaru/references/example.md) にあります。手順を説明する例は [例：Gitのmergeとrebase](./skills/tsutawaru/references/example-action.md) です。

## インストール

使っている環境に合うものを1つ選んでください。

| 使っている環境 | 入れ方 |
|---|---|
| Claude Code や Codex など（迷ったらこれ） | [1. npx skills add](#1-npx-skills-add) |
| Claude Code のプラグインとして管理したい | [2. Claude Code プラグイン](#2-claude-code-プラグイン) |
| Claude の Web 版・アプリ | [3. ZIPファイル](#3-zipファイルclaude-の-web-版アプリ) |

### 1. `npx skills add`

[Node.js](https://nodejs.org/) が必要です。ターミナルで実行します。

```bash
npx skills add kemii279/tsutawaru
```

新しい版にするときは、次を実行します。

```bash
npx skills update tsutawaru
```

### 2. Claude Code プラグイン

Claude Code の入力欄で、1行ずつ実行します。

```text
/plugin marketplace add kemii279/tsutawaru
```

```text
/plugin install tsutawaru@tsutawaru
```

この入れ方では、スキルの名前が `tsutawaru:tsutawaru` になります。

### 3. ZIPファイル（Claude の Web 版・アプリ）

1. [tsutawaru.zip](https://github.com/kemii279/tsutawaru/releases/latest/download/tsutawaru.zip) をダウンロードします。
2. 解凍せずに、Claude のスキル登録画面でアップロードします。

GitHub の「Download ZIP」で取ったファイルは形が違うので、上のリンクのものを使ってください。

## 使い方

ふだんの言葉で頼めば、AIがスキルを選んで使います。

```text
HTTPSの仕組みを、パソコンに詳しくない母にもわかるように説明して
```

```text
この手順書、読んでも動けないと言われた。直して
```

スキルが使われないときは、名前を書いて頼みます。

```text
tsutawaru で書いて。読むのは新入社員で、今日中に設定を終えてほしい
```

「誰が読むか」と「読んだあと何をしてほしいか」を添えると、推定が外れにくくなります。

## 限界

- 読み手の知識は推定です。外れたときは「〇〇は知っている」「〇〇がわからない」と伝えると、そこを直します。
- 書かれた内容が事実かどうかは保証しません。大事な数字や手順は確かめてください。
- 効果を数で測る検証は、まだしていません。
- 日本語で書かれたスキルです。ほかの言語の文章では試していません。
- 言い回しの推敲や図の作成は扱いません。スキルの説明文に出てくる `yomiyasu` と `intentional-design` は別のスキルで、入っていなくても使えます。

## 謝辞

リポジトリとREADMEの構成は [nanaism/yomiyasu](https://github.com/nanaism/yomiyasu) を参考にしました。AIが書いた日本語の言い回しを整えるスキルです。

## ライセンス

[MIT License](./LICENSE)

変更の記録は [CHANGELOG.md](./CHANGELOG.md) にあります。不具合や提案は [Issues](https://github.com/kemii279/tsutawaru/issues) へお願いします。
