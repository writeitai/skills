# Skills

Skills for AI agents, by [WriteIt.ai](https://writeit.ai). A skill is a folder
with written instructions that an agent, such as Claude Code, Codex or Cursor,
reads when a task calls for them.

| Skill | What it does |
| --- | --- |
| [design-corpus](skills/design-corpus/SKILL.md) | Keeps a project's decisions, the analysis behind them and its current design in one place in Git, so that both people and agents can read them. |

## Install

Run this in the root of your repository. You need [Node.js](https://nodejs.org).

```sh
npx skills add writeitai/skills --skill design-corpus
```

If the installer asks which agents you use, pick yours. Commit the files it adds,
and everyone who works in the repository gets the skill.

To get the latest version later, run `npx skills update design-corpus`.

## design-corpus

Decisions about a project usually end up spread over calls, chats and people's
heads. A few weeks later nobody is sure what was agreed, or why. An AI agent
knows even less, so it guesses.

This skill teaches the agent to write them down in one `design/` folder:

```text
design/
├── README.md        # where to find the answer to a question
├── decisions.md     # numbered list of the important decisions, with reasons
├── analysis/        # research, comparisons and open thinking
├── designs/         # what is agreed and how it should work now
└── proposals/       # good options that were not chosen, and when to revisit them
```

Only `decisions.md` and `designs/` are binding. Analysis can contain
disagreements and dead ends, because its job is to show how you got to the
decision.

### What you get

- **One place to look.** The current design, the decisions and the reasons are
  together, next to the code.
- **No repeated debates.** Each decision records the alternatives and why they
  lost.
- **Better work from agents.** They can read what was agreed instead of guessing.
- **Gaps and contradictions show up early.** An agent can read the whole folder
  and tell you what is missing or doesn't fit together.
- **A full history.** Git shows who changed what and when, and changes can be
  reviewed before they are accepted.

### How to use it

Talk to your agent in plain language. It picks up the skill when you ask about
a design or a decision. You don't need to know the folder structure.

| When you want to | Say |
| --- | --- |
| Start | "Set up the design corpus in this repository." |
| Write down an idea | "Here are my thoughts on onboarding: … Add them as analysis." |
| Compare options | "Should we use A or B? Write the analysis first, then recommend one." |
| Record a decision | "We decided to go with A because … Record the decision and update the design." |
| Find out what was agreed | "What did we decide about onboarding, and why?" |
| Check the plan | "Read the design corpus. What is missing, and what contradicts itself?" |
| Build something | "Implement the onboarding flow from the accepted design." |

If the agent doesn't pick up the skill by itself, mention it by name: "use the
design-corpus skill".

To make agents check the design before they write code, add this line to your
`AGENTS.md` or `CLAUDE.md`:

```text
Before you implement or change a feature, read design/README.md and the designs it links to.
```

### Example

[RememberStack](https://github.com/writeitai/remember-stack), our open-source
memory for AI agents, is built this way. Look at its
[decision log](https://github.com/writeitai/remember-stack/blob/main/decisions.md),
[analysis](https://github.com/writeitai/remember-stack/tree/main/plan/analysis)
and [designs](https://github.com/writeitai/remember-stack/tree/main/plan/designs).
Its folders are named differently: the decision log is in the root and the rest is
in `plan/`. The idea is the same.

## License

[Apache-2.0](LICENSE)
