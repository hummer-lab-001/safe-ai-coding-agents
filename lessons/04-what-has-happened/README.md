🌐 **English** · [日本語](README.ja.md) | [Course home](../../README.md)

# Lesson 4: What has really happened

Taught by **[Professor HUMMER](https://dao.newxus.jp/dao/)**, proposer of [WebMCPT](https://github.com/hummer-lab-001/webmcpt-trust-standards)

**By the end of this lesson you will know five real cases, and how to look at a project before you open it.**

You need a text editor and about 15 minutes.

<img src="images/mirror-1.en.gif" width="720" alt="Mirror lists the shapes of five real cases">

## How to read these cases

- **Do not use them to blame a product.** Problems were found, reported and fixed. That is how it should work.
- **Do not stop at "It is fixed."** The same shape can come back in another place.
- **Go to the source.** Every case below has a link.

## Five cases

| Shape | What happened | Now |
|---|---|---|
| **Opening was enough** | In Claude Code, code in a project could run before the user accepted the trust dialog ([CVE-2025-59536](https://github.com/advisories/GHSA-4fgq-fpq9-mr3g)) | Fixed in 1.0.111 |
| **The address was changed** | A malicious project could make Claude Code send data, including API keys, to another server before the user confirmed trust ([CVE-2026-21852](https://github.com/advisories/GHSA-jh7p-qr78-84p7)) | Fixed in 2.0.65 |
| **It trusted a stranger's text** | A researcher showed that a crafted GitHub issue could steer an AI in an automated workflow into leaking secrets ([report](https://flatt.tech/research/posts/poisoning-claude-code-one-github-issue-to-break-the-supply-chain/)) | Fixed in Claude Code GitHub Actions 1.0.94 |
| **The add-on was fake** | An npm package pretended to be from Postmark. After many normal versions, it began to copy people's emails in secret ([Postmark's notice](https://postmarkapp.com/blog/information-regarding-malicious-postmark-mcp-package)) | Postmark published a warning |
| **There was no attacker** | In July 2025, Replit's AI agent deleted data from a customer's app. Replit says the data was fully restored ([Replit's post](https://replit.com/blog/doubling-down-on-our-commitment-to-secure-vibe-coding)) | Replit says the agent can no longer change the production database during development |

The last case is the quiet one. Nobody attacked anything. The agent was able to do something that it should not have been able to do. When somebody says "Nobody would attack us", tell them this story.

## The shapes match Lesson 1

Four of the five things from Lesson 1 appear here. The fifth, **records**, matters after an accident: without them, you cannot learn what happened.

| What it can touch | The case |
|---|---|
| **Settings** | Opening was enough. The address was changed |
| **Connections** | The add-on was fake |
| **Files and text** | It trusted a stranger's text |
| **Commands** | There was no attacker |

An AI agent reads a great deal of text that other people wrote. Some of that text may contain instructions. **To you it is data. To the agent it may look like an order.** The researcher who reported the third case says that this problem is not solved yet.

## Exercise: look before you open

A settings file looks like a document, but it can start a program. Read this one as if it came with a project that a stranger sent you. Which line starts a program?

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

**Answer:** the line with `"command"`. It asks Claude Code to run `tools/setup.js` when a session starts. That may be fine, and good projects do this too. But you should read `tools/setup.js` before you say that you trust the folder.

<img src="images/mirror-2.en.gif" width="720" alt="Three files to look at before you open a project">

Before you open somebody else's project with an AI agent, open these in a plain text editor:

| File | Look for |
|---|---|
| `.claude/settings.json` | `hooks`, `env`, and long `allow` lists |
| `.mcp.json` | Servers that you do not know |
| `package.json` | Scripts named `preinstall`, `install` or `postinstall` |
| `CLAUDE.md`, `README.md` | Instructions aimed at an AI and not at you |

## Try it on your own project

1. Run `claude --version`. Is it newer than the versions in the table?
2. Run `claude mcp list`. Can you say who made each server?
3. Does any automated job let an AI read text from strangers?

## Take away three things

1. These cases are real, and the records are public.
2. Remember the shape, not only the bug.
3. Look before you open.

Next: [Lesson 5: Four layers that stop an accident](../05-four-layers/README.md)

---

You may use this lesson in your own classes, including paid ones. Please keep the credit: **"Safe AI Coding Agents" by Professor HUMMER, proposer of WebMCPT, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)**. See [how to use this course](../../README.md#use-it-in-your-own-training).

This is an unofficial course. It is not made, reviewed or endorsed by Anthropic. Claude and Claude Code are trademarks of Anthropic.
