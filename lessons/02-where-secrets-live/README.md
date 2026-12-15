🌐 **English** · [日本語](README.ja.md) | [Course home](../../README.md)

# Lesson 2: Where your secrets really are

Taught by **[Professor HUMMER](https://dao.newxus.jp/dao/)**, proposer of [WebMCPT](https://github.com/hummer-lab-001/webmcpt-trust-standards)

**By the end of this lesson you will have locked a file, found the same key in two other places, and counted where secrets live on your own computer.**

You need Claude Code and about 20 minutes. Use an empty practice folder and fake data only.

<img src="images/mirror-1.en.gif" width="720" alt="Mirror lists four places where secrets live">

## Not in the safe

Ask where the company's secrets are, and people think of contracts in a locked folder. But there is another kind of secret: the short text that makes systems work. API keys, database passwords, login tokens.

These cannot all sit in a safe. A program needs them each time it starts. They are spread around because they are *used*, not because people are careless. So "Never put a key there" often fails. **"Know where the keys are, and keep the agent away from them"** works better.

It is a common problem. GitGuardian counted about [28.65 million new secrets](https://blog.gitguardian.com/the-state-of-secrets-sprawl-2026/) in public GitHub commits in 2025.

## Four places

| Place | Why it is there | What people forget |
|---|---|---|
| **Project files** | Programs read them at the start | Old copies and test versions |
| **Environment variables** | Better than a file | Programs started there can read them |
| **Your home folder** | Tools save your login for you | You did not put it there, so you may not know |
| **Logs and history** | Work leaves copies | Copies often live longer than the original |

## Exercise: one key, three places

### 1. Set a fake key

Make an empty folder and open a terminal there. Set a fake key in that terminal.

PowerShell:

```powershell
$env:FAKE_KEY = "not-real"
```

macOS, Linux or Git Bash:

```bash
export FAKE_KEY=not-real
```

Make a file named `.env` in the folder with one line: `FAKE_KEY=not-real`

### 2. Lock the file

Make `.claude/settings.json` in the folder:

```json
{
  "permissions": {
    "deny": ["Read(.env)"]
  }
}
```

Start Claude Code **from the same terminal** and ask it to run `cat .env`. It should be denied. The file is locked.

### 3. Look in the second place

Ask it to run `printenv FAKE_KEY`. Claude Code may ask you first. It is a fake key, so you can allow it.

In our test, the key appeared. The rule protects the *file*. The same key was also in the environment.

### 4. Look in the third place

Close Claude Code. In your own terminal, search its saved conversations.

PowerShell:

```powershell
Get-ChildItem "$HOME\.claude\projects" -Recurse -Filter *.jsonl | Select-String "not-real" -List | Select-Object Path
```

macOS, Linux or Git Bash:

```bash
grep -rl "not-real" ~/.claude/projects
```

You should find a file. Claude Code [saves conversations on your computer](https://code.claude.com/docs/en/claude-directory) without encryption, for 30 days by default. What appeared on the screen is now in that record too.

<img src="images/mirror-2.en.gif" width="720" alt="cat .env is blocked, but printenv shows the fake key and the chat history keeps a copy">

We tested steps 2 to 4 with Claude Code 2.1.345 on Windows 11. When you finish, close that terminal so that the fake key is gone.

## You cannot take it back

If you lose a paper, you may find it again. Text is different. Once somebody has read a key, you cannot make it unread. So there are two kinds of secrets, and they need different plans:

| | Examples | Plan |
|---|---|---|
| **You can replace it** | API keys, passwords | Be ready to cancel it and make a new one quickly |
| **You cannot replace it** | Customer data, private records | Keep it where the agent cannot reach |

## Try it on your own computer

Count, and do not judge. How many secrets are in each of the four places? If you have never counted, start today. If you find a key that you no longer use, cancel it.

## Take away three things

1. Working secrets live in four places: project files, environment variables, your home folder, and logs.
2. Locking the file does not lock the copies.
3. You cannot take back a leaked key. You can only replace it.

Next: [Lesson 3: The access you hand to an agent](../03-the-access-you-give/README.md)

---

You may use this lesson in your own classes, including paid ones. Please keep the credit: **"Safe AI Coding Agents" by Professor HUMMER, proposer of WebMCPT, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)**. See [how to use this course](../../README.md#use-it-in-your-own-training).

This is an unofficial course. It is not made, reviewed or endorsed by Anthropic. Claude and Claude Code are trademarks of Anthropic.
