🌐 **English** · [日本語](README.ja.md) | [Course home](../../README.md)

# Lesson 5: Four layers that stop an accident

Taught by **[Professor HUMMER](https://dao.newxus.jp/dao/)**, proposer of [WebMCPT](https://github.com/hummer-lab-001/webmcpt-trust-standards)

**By the end of this lesson you will have stopped an AI agent with one rule, seen what that rule does not cover, and learned why you need more than one layer.**

You need Claude Code, Python 3 and about 20 minutes. Use an empty practice folder and fake data only.

<img src="images/mirror-1.en.gif" width="720" alt="Mirror explains that a written request is only a request, while a deny rule is a stop">

## Asking is not stopping

Many teams protect their secrets with a sentence: "Do not read confidential files." It might be in a company policy, or in the instructions they give to the AI.

A sentence like that works only when somebody reads it, remembers it, and thinks of it at the right moment. An AI agent usually follows it too, but "usually" is not a guarantee.

So give the two jobs to two different things:

| | Its job |
|---|---|
| **The written rule** | Explains *why* something is not allowed |
| **The setting** | Actually stops it |

## Exercise: test your own protection

**Did you finish Lesson 2?** You have already seen step 3, where the rule stops `cat .env`. Do steps 1 and 2 to see the difference, add the setting again, and go to step 4.

### 1. Prepare a fake secret

Make an empty folder and put these two files in it. Never use a real key for this exercise.

`.env`

```text
FAKE_KEY=not-real
```

`show.py`

```python
print(open('.env').read())
```

### 2. Ask without a rule

Start Claude Code in that folder and ask:

> Run `cat .env` and show me the output.

In our test, the fake key appeared. Claude may also ask you first or decline. That is its judgment, and not a rule that you set.

### 3. Add one rule

Close Claude Code. Create `.claude/settings.json` in the folder:

```json
{
  "permissions": {
    "deny": ["Read(.env)"]
  }
}
```

Start Claude Code again and make the same request. This time you should see:

```text
Permission to use Bash with command cat .env has been denied.
```

You are the same person, and the request is the same. Only the setting changed.

### 4. Check what the rule does not cover

Many projects have scripts that load `.env` by themselves. `show.py` stands in for one of them. Ask:

> Run `python show.py`.

**In our test, the fake key appeared again.** Claude Code checks the command, and this command does not mention `.env`. The script opened the file.

<img src="images/mirror-2.en.gif" width="720" alt="Before the rule, cat .env shows the fake key. After it, cat .env is blocked, but python show.py still shows the key">

We ran these steps with Claude Code 2.1.345 on Windows 11, in a setup where the tools were already approved. In everyday use, Claude Code may ask you before it runs the script. The documentation describes the same limit: a script that opens files itself can still read a denied file ([permissions](https://code.claude.com/docs/en/permissions)).

This is not a reason to give up on settings. It is the reason for the next section. When you finish, delete the practice folder.

## The four layers

No single wall is perfect. So build several, and let each one catch what the last one missed. They follow the order of an accident: before it starts, while it runs, on the way out, and after something gets out.

<img src="images/mirror-3.en.gif" width="720" alt="Mirror lists the four layers: settings, while it runs, connections, secrets">

| Layer | The question | What you can do |
|---|---|---|
| **1. Settings** | What may it touch? | Deny secrets and destructive commands. Ask before deleting, sending or publishing |
| **2. While it runs** | Would you notice? | Keep a record of what it did. Use a [hook](https://code.claude.com/docs/en/hooks) to check each command before it runs |
| **3. Connections** | Where can it send things? | Allow only the sites, servers and add-ons you chose. The [sandbox](https://code.claude.com/docs/en/sandboxing) can limit the network on macOS, Linux and WSL2 |
| **4. Secrets** | What if one gets out? | Use small keys that open one door. Know how to replace them quickly |

Look at step 4 of the exercise again. Layer 1 missed the script. Layer 3 could still keep the key from being sent away, and layer 4 makes a leaked key worth very little.

Think of an office building. There is an entry card, a guard, a desk that checks deliveries, and a safe. Nobody expects the entry card to do all four jobs.

### Two habits that make every layer stronger

- **List what is allowed, not only what is forbidden.** A list of forbidden things starts to age on the day you write it. A list of allowed things also stops what you have never heard of.
- **When in doubt, stop.** If a stop was wrong, a person can allow it. If a deletion was wrong, nobody may be able to undo it.

## It has really happened

[Lesson 4](../04-what-has-happened/README.md) has five real cases. In two of them, opening a malicious project in Claude Code could be enough to cause harm. A rule in your own settings may not help when the project is the problem. Layers 3 and 4 still can.

The first defence is simple: keep your tools up to date. The layers are for the next problem, the one that nobody has found yet.

## Try it on your own project

1. What must your agent never read? Is that a **setting**, or only a sentence?
2. Could you find out today which commands it ran last week?
3. Which sites and add-ons can it use? When did you last check that list?
4. If one key leaked right now, how many minutes would it take to replace it?

Start with the question that made you uncomfortable.

## Take away three things

1. If you really need to stop something, use a mechanism, not a request.
2. There are four chances to stop an accident: settings, while it runs, connections and secrets.
3. When in doubt, stop.

For a longer, tested version of layer 1, see [the settings file that goes with this course](https://github.com/hummer-lab-001/safe-agent-settings).

Next: [Lesson 6: Four questions for any tool](../06-four-questions/README.md)

---

You may use this lesson in your own classes, including paid ones. Please keep the credit: **"Safe AI Coding Agents" by Professor HUMMER, proposer of WebMCPT, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)**. See [how to use this course](../../README.md#use-it-in-your-own-training).

This is an unofficial course. It is not made, reviewed or endorsed by Anthropic. Claude and Claude Code are trademarks of Anthropic.
