# claude-professor

**Learn system design while you build something real.** claude-professor is a Claude Code plugin for the talk you should have before you write code. You bring the idea, and it works out the design with you.

On the decisions that matter most, you say what you'd do first. If your idea breaks, it shows you the exact order of events where it breaks, names the concept, and lets you fix it. You learn the ones your design needs, in a sentence or two, at the moment a decision turns on them. There are no lessons, no quizzes and no scores.

You end up with a short design doc to build from, and you can explain why the design is the way it is.

**Version 6 is a rewrite.** Versions up to 5 taught concepts before each design step, scheduled reviews with spaced repetition and kept scores. The lessons used up time and tokens before anything got built, so 6 keeps the design conversation and explains a concept only when a decision needs it. The commands `/whiteboard`, `/analyze-architecture` and `/professor-teach` are gone. Notes that older versions saved on your computer aren't touched or used.

Inside Claude Code the plugin is called `professor`, because plugin names that start with `claude-` are reserved.

## Install

In Claude Code:

```
/plugin marketplace add theadityamittal/claude-professor
/plugin install professor@claude-professor
```

If you already have version 5 or earlier, run these in your terminal instead, then restart Claude Code. They move you to the new plugin name:

```
claude plugin marketplace update claude-professor
claude plugin install professor@claude-professor
```

To try it without installing, clone this repository and run `claude --plugin-dir ./claude-professor`.

## Use

```
/professor:design an app where students order from the canteen before the rush
```

Or just say it: "help me design the system before I write code".

What happens next:

1. **Problem.** A few short questions, then a playback with what's in and out of scope.
2. **Decisions.** About four. For the one or two that matter most, you say what you'd do first. If your idea breaks, you see the exact order of events where it breaks, and you fix it.
3. **Review.** It checks the design against a list of common failures (double taps, retries, late events, moving existing data, a way back) and shows you the findings that change something. Then it lists what it assumed and asks which are wrong.
4. **Doc.** `docs/design/<name>.md`, two to four pages: requirements, a diagram, the data model, decisions with alternatives, failures, and a build order with checks.

A small change to an existing project skips all that: one message with one design, and a yes. If you're in a hurry, say "you decide" and it stops asking what you'd do.

## What it remembers

After a design, it notes up to five ideas that changed a decision, one line each, in `~/.claude-professor/ideas.md`. Next time a design needs one of them:

- **You used it on your own recently:** it skips the explanation.
- **It had to be shown to you, or it's been over six months:** it asks what you'd do first, and reminds you only if you need it.

It never raises an idea your design doesn't need, and there are no scores or review dates. The file stays on your computer, so edit it or delete it whenever you like. Claude Code may ask you before it writes there.

## What it costs

The whole plugin is one instruction file of about 2,000 tokens, loaded when you start a design. There are no scripts, hooks, servers or background agents. It stores the doc in your project, and the short list of ideas described above.

## How it was tested

Every session below was simulated: a model played the assistant, and another played the user, holding facts and wrong beliefs that it only revealed when they came up. **No real users have been measured yet.** The comparison is always plain Claude Code in plan mode.

### Harder projects, built and tested

Four projects: shift scheduling for clinics (new), plans and usage billing (existing code), shipping labels with an unreliable carrier (existing code), and one app split between two companies (existing code). For each, a separate model wrote about ten hidden facts, a requirement that arrives midway, a follow-up feature, and about 40 hidden tests that run against the finished service. The designs were then built and tested. The plan mode builder kept its whole conversation; the claude-professor builder got only the doc, in a fresh session.

| | claude-professor 6, first draft | Plain plan mode | No planning |
|---|---|---|---|
| Designs built | 12 | 12 | 4 |
| Hidden checks passed | 474 of 477 | 467 of 477 | 140 of 159 |
| Builds that passed every check | 9 | 7 | 1 |
| Session preferred by a blind reviewer | 12 of 16 | 4 of 16 | |
| Better conversation (2 ties) | 13 of 16 | 1 of 16 | |
| Better design doc (5 ties) | 5 of 16 | 6 of 16 | |
| Better build (6 ties) | 6 of 16 | 4 of 16 | |
| User messages, on average | 13 | 9 | |
| Words shown to the user | about 1,900 | about 2,600 | |
| Words in the doc | about 1,500 | about 2,700 | |

A follow-up feature added to 11 builds of each kind passed all of its own tests in the claude-professor builds, and in 9 of the 11 plan mode builds.

What that says: talking first matters more than which tool you talk with. claude-professor's lead is in the conversation, where more wrong ideas get corrected and more of the reasons land. On the finished code the lead is small, and on the clinic project there was none.

**What changed for 6.0.0.** The docs in the first draft left a builder too much to guess, and it sometimes accepted a user's rule that breaks on a real case, such as counting every month as 30 days. It now tries such rules on a real case, lists its assumptions in the conversation instead of the doc, and is exact about refusals and limits. In four more sessions, two of them on an earlier wording of the doc section, reviewers preferred it in 3 of 4, and the builds passed 157 of 159 checks. Those sessions reused three of the four projects that the changes came from, so treat them as a check that nothing broke, not as proof. Docs for these big changes now run to about 2,000 words, over the target the instructions set.

### The memory

Four sessions with a returning user on the billing project, two with a memory file and two without. She had one idea solid, one half remembered and one forgotten. In four blind pairings, reviewers found the session with the memory better for a returning user in 3 and level in 1. On the whole session they were split: 2 for the memory, 1 against, 1 level. The sessions were no shorter. One was built, and it passed all 40 hidden checks.

### Earlier: design docs only

Six smaller projects, 8 sessions with claude-professor and 10 with plan mode, ranked by two blind graders. claude-professor's doc ranked higher in 25 of 28 comparisons, and in 9 of 12 on the one project that was never used to improve it. For small changes it tied with plain Claude Code.

### Limits

- Simulated users answer more patiently and more consistently than people do.
- The reviewers were models too. The hidden tests are the firmer evidence. A shared helper and four of the tests turned out to reject reasonable designs, so I corrected them and re-ran both sides.
- It asks for more of your messages: about four more than plan mode on the harder projects.
- The sessions ran in a stand-in for Claude Code, on large models only. Smaller ones haven't been tried.

If you use it, open an issue and say where it wasted your time.

`evals/` has five cases for `claude plugin eval .`: a new project, a small change, a wrong idea, a user in a hurry, and an unrelated request that should be left alone. They call the model on your account. They pass the format check but have no recorded results yet.

## Develop

```
claude plugin validate .
claude plugin eval .
claude plugin eval . --model sonnet --runs 1
```

Everything the plugin does is in `skills/design/SKILL.md`. When you change it, keep it short, and only add a rule after seeing the same problem twice.

## License

MIT
