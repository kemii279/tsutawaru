# tsutawaru（つたわる）

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![GitHub release](https://img.shields.io/github/v/release/kemii279/tsutawaru)](https://github.com/kemii279/tsutawaru/releases)

**文章をわかりやすくするスキルです。** スキルとは、AIに渡す作業の手順書です。

一度AIに入れれば、「わかりやすく説明して」と頼むだけで使えます。

このREADMEは、スキル「tsutawaru」を使用して作成しました。

## 文章はどのように変わる？

質問：激辛スナックを食べると、「辛い」と感じるのはなぜ？

| 直す前 | 直した後 |
|---|---|
| 唐辛子に含まれるカプサイシンが、感覚神経のTRPV1受容体を活性化し、灼熱痛を引き起こすためです。 | 口の中には、やけどしそうな熱さを感じ取るセンサーがあります。<br><br>唐辛子の成分も、このセンサーを反応させます。<br><br>だから、熱くないスナックでも、やけどしたときのようにヒリヒリします。<br><br>このヒリヒリを、人は「辛さ」として認識しています。 |

一文に入れる「新しいこと」を、1つに減らしました。

この例は、スキルに付けている解説用のものです。AIの出力をそのまま載せたものではありません。

## スキルを入れる前に知っておくこと

- **料金**：スキルは無料です。AIの利用料は、お使いのサービスによります。
- **中身**：文章のファイルだけです。プログラムは入っていません。
- **やめたいとき**：いつでも消せます。[消し方](#スキルを消したいときは)

## スキルの入れ方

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

AIが実行の許可を求めてきたら、コマンドが上と同じか確かめてから許可します。

入れたあとにスキルが使われないときは、新しい会話を開いてください。

### C. コマンドを1行打つ

[Node.js](https://nodejs.org/) が入ったパソコンのターミナル（文字で命令を打つ画面）で実行します。

```bash
npx skills add kemii279/tsutawaru -g
```

どのAIに入れるかを聞かれたら、使っているものを選びます。

Windowsで「スクリプトの実行が無効」（running scripts is disabled）というエラーが出たら、`npx` を `npx.cmd` に変えて実行してください。更新や削除のときも同じです。

## スキルの使い方

まず、気になっていることを1つ、こう頼んでみてください。

```text
クレジットカードの仕組みを、わかりやすく説明して
```

人に送る文章にも使えます。

```text
この手順書、読んでも作業に移れないと言われた。直して
```

- **読む人に合わせたいとき**：「読むのは新入社員で、今日中に設定を終えてほしい」のように、誰が読んで何をするかを添えます。
- **スキルが使われないとき**：「tsutawaru で書いて」と名前を入れて頼みます。

---

ここまでで使い始められます。この先は、気になるところだけ読んでください。

## どのようにしてわかりやすくする？

文章が伝わらない原因を3つに分けて、1つずつ取り除きます。

| 伝わらない原因 | スキルがすること |
|---|---|
| 知らない言葉や理屈が一度に出てくる | 一文ごとに増える新しいことを数え、多すぎる所から分ける |
| 「状況に応じて選ぶ」のように、判断が読み手に残る | おすすめを1つ決めるか、「XならA、違えばB」の形にする |
| 失敗したらどうなるかや、元への戻し方が書かれておらず、不安で手が止まる | 起きることと戻し方を書く。本当のリスクは隠さない |

AIは書く前に、読み手が何を知っていて、何をしたいかを推定します。推定できないときは、短く質問します。

読み手のためにならない行動へ誘導することは、スキルの規則で禁じています。

このスキルは、一文を読むごとに増える新しいことを、1つまでにすることを目指します。実際にどのように直すかは、次の2つの例で読めます。

- [例1：難しい説明を直す](./skills/tsutawaru/references/example.md)：激辛スナックを「辛い」と感じる理由を、一歩ずつ読める形にします。
- [例2：伝わらない連絡を直す](./skills/tsutawaru/references/example-action.md)：文化祭の係を集めるLINEを、読んだ人がすぐ返信できる形にします。

## このスキルにできないことは？

- **事実の保証**：大事な数字や手順は、ご自身で確かめてください。
- **読み手の完全な把握**：推定が外れたら「〇〇は知っている」「〇〇がわからない」と伝えると、そこを直します。
- **効果の証明**：どれだけわかりやすくなるかを、数で測る検証はまだしていません。
- **日本語以外の文章**：試していません。
- **言い回しの推敲や図の作成**：別のスキルの役目です。このスキルの説明文には `yomiyasu` と `intentional-design` という名前が出てきますが、どちらも入れなくて大丈夫です。

## スキルを消したいときは？

- **Aで入れた場合**：[claude.ai/customize/skills/yours](https://claude.ai/customize/skills/yours) でスキルを開き、右上のスイッチをオフにします。完全に消すなら、続けて「...」→「Delete」を選びます。
- **BかCで入れた場合**：AIに「tsutawaruスキルを消して」と頼むか、次を実行します。

```bash
npx skills remove tsutawaru -g
```

## スキルを新しい版にするには？

- **Aで入れた場合**：新しい tsutawaru.zip を登録し直します。
- **BかCで入れた場合**：AIに「tsutawaruスキルを新しい版にして」と頼むか、次を実行します。

```bash
npx skills update tsutawaru -g
```

変更の記録は [CHANGELOG.md](./CHANGELOG.md) にあります。

## Claude Code のプラグインとして入れるには？

Claude Code の入力欄で、1行ずつ実行します。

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
