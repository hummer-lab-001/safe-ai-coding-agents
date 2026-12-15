🌐 **English** · [日本語](README.ja.md) | [Course home](../../README.md)

# Lesson 6: Four questions for any tool

Taught by **[Professor HUMMER](https://dao.newxus.jp/dao/)**, proposer of [WebMCPT](https://github.com/hummer-lab-001/webmcpt-trust-standards)

**By the end of this lesson you will be able to check any AI tool, even one that you first saw today.**

You need the public documents of one AI tool and about 20 minutes.

<img src="images/mirror-1.en.gif" width="720" alt="Mirror shows four questions to ask instead of: is it safe?">

## "Is it safe?" has no answer

New tools keep appearing. If you try to remember them all, you will always be behind. And nobody can honestly answer "Is it safe?" with a yes or a no.

So ask questions that *do* have answers. There are four, and they match the four layers in Lesson 5.

| | The question | Ask it in two steps |
|---|---|---|
| **1. Limits** | Can I limit it? | What can it touch? Can I make that smaller, folder by folder or action by action? |
| **2. Records** | Can I see what it did? | Is there a record? Can I stop it while it works? |
| **3. Connections** | Can I choose where it connects? | Where does it send things? Can I fix that list? |
| **4. Data** | Where does my information go? | Where is it kept, and for how long? Can I avoid handing it over? |

The second step is the important one. A tool that can do a lot is not a bad tool. The problem is a tool that can do a lot and cannot be limited.

Choosing a car is the same. A fast car is a good thing. First, check the brakes.

## Use four answers, not a score

Write one of these for each question: **Yes / Partly / No / Not sure**.

Do not add up points. A high score can hide one dangerous "No".

<img src="images/mirror-2.en.gif" width="720" alt="Example answers: yes, partly, not sure">

"Not sure" is the most useful answer. It becomes your next question to the maker. Ask in writing before you start to use the tool.

## Example: Claude Code

We read the public documents on 2026-12-15. They change, so check them again.

| Question | Answer | What we found |
|---|---|---|
| **Limits** | Partly | There are gaps. [Permission rules](https://code.claude.com/docs/en/permissions) can allow, ask or deny. Lesson 5 shows a gap |
| **Records** | Yes | Protect them, too. Conversations are [saved on your computer](https://code.claude.com/docs/en/claude-directory), unencrypted, for 30 days by default |
| **Connections** | Partly | You can list the connected servers with `claude mcp list`. The [sandbox](https://code.claude.com/docs/en/sandboxing) can limit the network, on macOS, Linux and WSL2 |
| **Data** | Partly | It depends on your plan. Personal plans have a setting for model training. Business plans are not used for training unless the customer agrees ([data usage](https://code.claude.com/docs/en/data-usage)) |

Notice that no answer is a simple "safe". Each one tells you what to do next.

## Exercise: a tool you have never seen

Choose an AI tool that you do not know well, and open its public documents. Give yourself 15 minutes and look for these words:

| Question | Words to look for |
|---|---|
| Limits | permissions, access control, scope |
| Records | logs, audit, history, stop |
| Connections | integrations, extensions, network, allowlist |
| Data | retention, training, privacy, delete |

Write one answer for each question, with a link. Then circle every "Not sure". That is your list for the maker.

You do not need to know the tool. You need to know what to ask.

## Already using one?

Ask the same questions about the tool you have. Sometimes the limit exists, but nobody switched it on. Switching it on may cost you nothing.

## Take away three things

1. Replace "Is it safe?" with four questions: limits, records, connections and data.
2. Answer Yes, Partly, No or Not sure. Do not use a score.
3. "Not sure" is your next question, not a failure.

## You finished the course

You know what an agent can touch, where the secrets are, what access to give, what has happened before, how to build layers, and what to ask next.

**Next step:** put the tested settings file, [Safe Agent Settings](https://github.com/hummer-lab-001/safe-agent-settings), into one project today. Then teach one lesson to somebody else. Teaching is a good way to remember it.

---

You may use this lesson in your own classes, including paid ones. Please keep the credit: **"Safe AI Coding Agents" by Professor HUMMER, proposer of WebMCPT, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)**. See [how to use this course](../../README.md#use-it-in-your-own-training).

This is an unofficial course. It is not made, reviewed or endorsed by Anthropic. Claude and Claude Code are trademarks of Anthropic.
