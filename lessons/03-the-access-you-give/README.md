🌐 **English** · [日本語](README.ja.md) | [Course home](../../README.md)

# Lesson 3: The access you hand to an agent

Taught by **[Professor HUMMER](https://dao.newxus.jp/dao/)**, proposer of [WebMCPT](https://github.com/hummer-lab-001/webmcpt-trust-standards)

**By the end of this lesson you will have given an agent a short list of permissions, and watched other actions stop.**

You need Claude Code, Git and about 15 minutes. Use an empty practice folder.

<img src="images/mirror-1.en.gif" width="720" alt="Mirror compares an agent to a new colleague and lists four things to decide">

## The front door

Many break-ins do not break anything. Somebody finds a real key and walks in through the front door. The record shows a normal login, so it is easy to miss.

Lesson 2 counted where those keys are. This lesson asks a different question: **when a key is used, how many doors does it open?**

## Two kinds of identity

| | People | Machines |
|---|---|---|
| **Examples** | Staff, contractors | Nightly jobs, integrations, API keys |
| **Start** | The day they join | The day somebody needed it |
| **List** | Usually exists | Often missing |
| **End** | The day they leave | Often never |

Machine identities are hard to look after. There are many of them, they are easy to miss, they often get more power than they need, and nobody tells them to leave.

**An AI agent is a new one.** It can read files, run commands and connect to other systems. It usually works with *your* access, at the speed of a machine. Starting to use an agent is like hiring somebody.

So do what you would do for a new colleague:

1. **Give only the keys the job needs.**
2. **Keep a record of the work.**
3. **Put one person in charge.**
4. **Decide the end date on the first day.**

## Exercise: a short list of permissions

In Lesson 5 you will write what is *forbidden*. Here you do the opposite, and write what is *allowed*.

Make an empty folder and run `git init` in it. Then create `.claude/settings.json`:

```json
{
  "permissions": {
    "defaultMode": "dontAsk",
    "allow": ["Read", "Bash(git status)"]
  }
}
```

In `dontAsk` mode, Claude Code does not stop to ask. It refuses actions that would need your approval, unless you allowed them.

Start Claude Code there and ask it to run these, one at a time:

| Ask Claude to run | What we saw |
|---|---|
| `git status` | It ran |
| `touch a.txt` | Denied |
| `curl --version` | Denied |

<img src="images/mirror-2.en.gif" width="720" alt="git status runs. touch and curl are blocked">

You never wrote a rule about `curl`. It stopped because it was not on the list. Simple read-only commands, such as `ls`, still ran in our test. "Not on my list" does not mean "nothing at all", so **test your list, and do not trust it only because you wrote it.**

We tested this with Claude Code 2.1.345 on Windows 11, with Git Bash.

## Try it on your own project

1. Whose access does your agent use? Is that more than the job needs?
2. Which integrations have nobody in charge?
3. When somebody leaves, what happens to the keys they made?

## Take away three things

1. Intruders can walk in with a real key, and the record looks normal.
2. An AI agent is a new identity. Treat it like a new colleague.
3. A list of what is allowed also stops what you never thought of.

Next: [Lesson 4: What has really happened](../04-what-has-happened/README.md)

---

You may use this lesson in your own classes, including paid ones. Please keep the credit: **"Safe AI Coding Agents" by Professor HUMMER, proposer of WebMCPT, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)**. See [how to use this course](../../README.md#use-it-in-your-own-training).

This is an unofficial course. It is not made, reviewed or endorsed by Anthropic. Claude and Claude Code are trademarks of Anthropic.
