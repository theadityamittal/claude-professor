# Design Talk

A Claude Code plugin for working out a system design before you write code. You bring the idea. It settles the problem and scope with you, works through the few decisions that matter, checks the result for what would go wrong, and leaves you with a short design doc to build from.

You learn the concepts as you go, but only the ones your design needs, in a sentence or two, at the moment a decision turns on them. There are no lessons, no quizzes and no scores.

## Install

To try it from a folder:

```
claude --plugin-dir ./design-talk
```

From a GitHub repository with these files at its root:

```
/plugin marketplace add OWNER/REPO
/plugin install design-talk@design-talk
```

## Use

```
/design-talk:design an app where students order from the canteen before the rush
```

Or just say it: "help me design the system before I write code".

What happens next:

1. **Problem.** A few short questions, then a playback with what's in and out of scope.
2. **Decisions.** At most four. For the one or two that matter most, you say what you'd do first. If your idea breaks, you see the exact order of events where it breaks, and you fix it.
3. **Review.** It checks the design against a list of common failures (double taps, retries, late events, moving existing data, a way back) and shows you the findings that change something.
4. **Doc.** `docs/design/<name>.md`, two or three pages: requirements, a diagram, the data model, decisions with alternatives, failures, and a build order with checks.

A small change to an existing project skips all that: one message with one design, and a yes. If you're in a hurry, say "you decide" and it stops asking what you'd do.

## What it costs

The whole plugin is one instruction file of about 1,500 tokens, loaded when you start a design. There are no scripts, hooks, servers or background agents, and nothing is stored except the doc it writes in your project.

## How it was tested

I compared it with plain Claude Code in plan mode on six projects: payment webhooks, a canteen app, a support assistant, notifications, stock for a chain of pharmacies, and a supplier price import. In every session a model played both sides. The one playing the user held facts and wrong beliefs that it only revealed when asked. Two graders then ranked the designs without knowing which tool made them.

| | Design Talk | Plain plan mode |
|---|---|---|
| Sessions | 8 | 10 |
| Design ranked higher, head to head | 25 of 28 | 3 of 28 |
| Who, problem and scope settled before designing | 7 of 8 | 0 of 10 |
| Wrong ideas that the user later reasoned about correctly | 17 of 24 | 4 of 30 |
| User messages, on average | 11 | 6 |
| Text shown to the user, in tokens | about 2,100 | about 2,200 |
| Factual slips the graders found | 7 | 3 |

How to read this:

- It takes about five more messages than plan mode. That's the price of settling the problem first and letting you make the decisions.
- I improved the instructions between rounds, using five of these projects. The supplier import was never used that way. There the designs ranked higher in 9 of 12 comparisons, so expect a smaller gap on your own project than the table shows.
- Explaining more means more chances to be wrong. Three of the slips were about how MySQL locks rows. A line in the instructions now says to check instead of stating it, and I haven't measured whether that helps.
- For small changes it ties with plain Claude Code.
- No real users have been measured yet, and the sessions ran in a stand-in for Claude Code. If you try it, open an issue and say where it wasted your time.

`evals/` has five cases for `claude plugin eval .`: a new project, a small change, a wrong idea, a user in a hurry, and an unrelated request that should be left alone. They call the model on your account. They pass the format check but have no recorded results yet.

## Develop

```
claude plugin validate .
claude plugin eval .
```

Everything the plugin does is in `skills/design/SKILL.md`. When you change it, keep it short, and only add a rule after seeing the same problem twice.

## License

MIT
