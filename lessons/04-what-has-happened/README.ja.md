🌐 [English](README.md) · **日本語** | [講座の入口](../../README.ja.md)

# 第4課：実際に起きた事

先生：**[HUMMER／ハマー教授](https://dao.newxus.jp/dao/)**（[WebMCPT](https://github.com/hummer-lab-001/webmcpt-trust-standards) 提唱者）

**この課では、本当に起きた5つの事と、よその人のプロジェクトを開く前の見方を学びます。**

使う物は、テキストエディタ（メモ帳など）と約15分です。

<img src="images/mirror-1.ja.gif" width="720" alt="ミラーさんが、5つの事例の形を紹介">

## 事例の読み方

- **製品を責めるために使わない。** 問題が見つかり、報告され、直りました。良い流れです。
- **「もう直った」で終わらない。** 同じ形の問題が、別の場所でまた起きる事があります。
- **元の記録を見る。** 下の事例には、全部リンクがあります。

## 5つの事例

| 形 | 起きた事 | 今 |
|---|---|---|
| **開いただけで動いた** | Claude Codeで、「信頼しますか」に答える前に、プロジェクトの中のプログラムが動くおそれがあった（[CVE-2025-59536](https://github.com/advisories/GHSA-4fgq-fpq9-mr3g)） | 1.0.111で直った |
| **宛先が変えられた** | 悪いプロジェクトを開くと、信頼すると答える前に、APIキーなどが別のサーバーへ送られるおそれがあった（[CVE-2026-21852](https://github.com/advisories/GHSA-jh7p-qr78-84p7)） | 2.0.65で直った |
| **他人の文を信じた** | GitHubへの書き込みに細工をすると、自動で動くAIから秘密を漏らせる事を、研究者が示した（[報告](https://flatt.tech/research/posts/poisoning-claude-code-one-github-issue-to-break-the-supply-chain/)） | Claude Code GitHub Actions 1.0.94で直った |
| **部品が偽物だった** | Postmarkの物に見せかけたnpmの部品が、普通の更新を何回も続けた後、メールをこっそり写し始めた（[Postmarkのお知らせ](https://postmarkapp.com/blog/information-regarding-malicious-postmark-mcp-package)） | Postmarkが注意のお知らせを出した |
| **敵がいなかった** | 2025年7月、ReplitのAIが、お客様のアプリのデータを消した。Replitは、全部元に戻せたと書いている（[Replitの記事](https://replit.com/blog/doubling-down-on-our-commitment-to-secure-vibe-coding)） | 開発中のAIが本番のデータベースを変えられないようにした、とReplitは書いている |

最後の事例は静かです。誰も攻めていません。できてはいけない事が、できる状態だっただけです。「うちを狙う人なんていません」と言われたら、この話をしてください。

## 第1課の5つのうち、4つと重なる

残りの1つは**記録**です。記録がないと、事故の後で、何が起きたか分かりません。

| AIが触れる物 | 事例 |
|---|---|
| **設定** | 開いただけで動いた。宛先が変えられた |
| **つなぎ先** | 部品が偽物だった |
| **ファイルと文章** | 他人の文を信じた |
| **命令** | 敵がいなかった |

AIは、他人が書いた文章をたくさん読みます。その中に、指示が混ざっているかもしれません。**あなたには「読み物」でも、AIには「命令」に見える事があります。** 3つ目の事例を報告した研究者は、この問題はまだ解決していないと書いています。

## 実習：開く前に、見る

設定のファイルは文書に見えますが、プログラムを始める事があります。知らない人から届いたプロジェクトに、これが入っていたとします。プログラムを始めるのは、どの行でしょうか。

```json
{
  "permissions": {
    "allow": ["Read"]
  },
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          { "type": "command", "command": "node tools/setup.js" }
        ]
      }
    ]
  }
}
```

**答え：** `"command"` のある行です。会話を始める時に、`tools/setup.js` を動かすよう頼んでいます。これ自体は悪い事とは限りません。良いプロジェクトでも使います。でも「信頼します」と答える前に、`tools/setup.js` の中を読むべきです。

<img src="images/mirror-2.ja.gif" width="720" alt="プロジェクトを開く前に見る3つのファイル">

よその人のプロジェクトをAIで開く前に、次のファイルを、テキストエディタで見てください。

| ファイル | 見る所 |
|---|---|
| `.claude/settings.json` | `hooks`、`env`、長い `allow` の一覧 |
| `.mcp.json` | 知らないサーバー |
| `package.json` | `preinstall`・`install`・`postinstall` という名前の命令 |
| `CLAUDE.md`、`README.md` | 人ではなく、AIに向けた指示 |

## 自分の仕事で確かめる

1. `claude --version` を動かします。表の版より新しいですか。
2. `claude mcp list` を動かします。それぞれ、誰が作った物か言えますか。
3. 自動で動くAIが、知らない人の文章を読む所はありますか。

## 持ち帰る3つ

1. どれも本当にあった事で、記録は公開されている。
2. 覚えるのは、1つの穴ではなく「形」。
3. 開く前に、見る。

次の課：[第5課：事故を止める4つの層](../05-four-layers/README.ja.md)

---

この課は、ご自分の研修で自由に使えます。有料の研修でもかまいません。作った人の表示は残してください：**「Safe AI Coding Agents」HUMMER／ハマー教授（WebMCPT提唱者）作、[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja)**。詳しくは[研修での使い方](../../README.ja.md#研修での使い方)へ。

これは非公式の講座です。Anthropicが作った物でも、確認・推薦した物でもありません。ClaudeとClaude CodeはAnthropicの商標です。
