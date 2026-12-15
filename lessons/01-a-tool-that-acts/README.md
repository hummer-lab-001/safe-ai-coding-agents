🌐 **English** · [日本語](README.ja.md) | [Course home](../../README.md)

# Lesson 1: AI became a tool that acts

Taught by **[Professor HUMMER](https://dao.newxus.jp/dao/)**, proposer of [WebMCPT](https://github.com/hummer-lab-001/webmcpt-trust-standards)

**By the end of this lesson you will know what your AI agent can touch, and which commands it runs without asking you.**

You need Claude Code and about 15 minutes. Use an empty practice folder.

<img src="images/mirror-1.en.gif" width="720" alt="Mirror lists five things an agent can touch: files, commands, connections, records, settings">

## The old rule was right

"Do not paste confidential text into the AI." When AI only answered questions, that rule covered most of the risk. The AI saw the text you gave it, and nothing else.

Keep that rule. It is still needed, but it is no longer enough.

| A tool that answers | A tool that acts |
|---|---|
| You give it text | You give it a goal |
| It writes an answer | It looks for what it needs, then does the work |
| It sees only what you paste | It can reach things you never showed it |

Think of a helper behind a counter, who sees only the papers you hand over. Now imagine that the helper works inside your office. Asked to find out why something is broken, the helper opens the drawers. Nobody did anything wrong. It is simply a different job.

So the question changes. It used to be "What should I not type?" Now it is **"How far may it reach?"**

## Five things it can touch

| | What it means | Ask yourself |
|---|---|---|
| **Files** | It finds and reads files by itself | Which folders are open to it? |
| **Commands** | It runs programs on your computer | Which ones run without asking? |
| **Connections** | It uses websites, servers and add-ons | Who added each one? |
| **Records** | What it saw can stay in a log | Who can read the log? |
| **Settings** | These control the other four | Who can change them? |

The last row matters most. If somebody changes the settings, the other four can open at once.

## Exercise: what runs without asking?

Claude Code has several [permission modes](https://code.claude.com/docs/en/permission-modes). Interactive sessions can start in Auto mode, where a second check reviews actions instead of you. For this exercise, use Manual mode so that you can see each question.

1. Make an empty folder, open a terminal there, and start Claude Code in Manual mode: `claude --permission-mode default`
2. Before each request, guess: will it run, or will it ask?

| Ask Claude to run | Your guess | What we saw |
|---|---|---|
| `ls -a` | | It ran |
| `whoami` | | It ran |
| `touch a.txt` | | It asked first |

<img src="images/mirror-2.en.gif" width="720" alt="ls -a and whoami run. touch a.txt asks first">

Claude Code runs a set of [read-only commands](https://code.claude.com/docs/en/permissions) without asking, and `cat` is one of them. That makes sense, because looking around is part of the work. It also means that **a file can be read without a question, unless a rule stops it.** Lesson 2 shows why that matters.

We tested these commands with Claude Code 2.1.345 on Windows 11, with Git Bash.

## Try it on your own project

1. Type `/permissions` in Claude Code. Can you explain every rule you see?
2. Which of the five things have you never checked?

## Take away three things

1. AI changed from a tool that answers to a tool that acts.
2. It can touch five things: files, commands, connections, records and settings.
3. The new question is "How far may it reach?"

Next: [Lesson 2: Where your secrets really are](../02-where-secrets-live/README.md)

---

You may use this lesson in your own classes, including paid ones. Please keep the credit: **"Safe AI Coding Agents" by Professor HUMMER, proposer of WebMCPT, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)**. See [how to use this course](../../README.md#use-it-in-your-own-training).

This is an unofficial course. It is not made, reviewed or endorsed by Anthropic. Claude and Claude Code are trademarks of Anthropic.
