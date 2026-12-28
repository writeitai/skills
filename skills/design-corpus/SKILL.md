---
name: design-corpus
description: How this repository records its thinking and its design. design/analysis/ holds the bulk of the thinking, design/designs/ the binding accepted design, design/proposals/ the live unchosen alternatives, and design/decisions.md the high-level decision log. Use this whenever you create, edit, review, or accept a design document, record an architecture or product decision, research a design area, weigh alternatives ("should we use X or Y"), or set up the design/ directory — even if the task only says "write a design", "add analysis", "document this decision", or "compare options".
license: Apache-2.0
---

# Design corpus

A design program's output is not the conversation that produced it — it is a
corpus of documents that a stranger (human or agent, months later, zero
context) can read cold and trust. The structure below exists to force one
habit: **think long and hard, in writing, before deciding.** A decision made
without visible analysis is indistinguishable from a guess, and gets
relitigated forever.

## The four places

Everything lives in `design/` at the repository root:

```text
design/
├── README.md        # index: where to find the binding answer to a question
├── decisions.md     # numbered log of high-level decisions
├── analysis/        # research and reasoning, non-binding
├── designs/         # accepted design, binding
└── proposals/       # viable alternatives that were not chosen
```

- **`design/analysis/`** — the bulk of the thinking lives here. Research,
  audits, cost models, comparisons, drill-downs, working notes. Analysis is
  non-binding: documents may disagree with each other, reach dead ends, or be
  superseded — that is healthy and stays visible. Most of the corpus by volume
  should be analysis.
- **`design/designs/`** — the accepted, binding **current state**, not an
  additive record of every design ever accepted. A future implementer must
  be able to read it cold and understand the current scope, contracts,
  flows, costs, failure/recovery behavior, and rationale. When a new design
  changes old logic, reconcile every affected binding document: update or
  remove superseded rules, examples, implementation contracts, and links.
  Remove a wholly obsolete design from the binding set or reduce its old
  path to a short pointer to the successor when inbound links need
  continuity. Keep history in analysis, the decision log, and git history.
  A supersession banner does not make a contradictory body an acceptable
  current design.
- **`design/proposals/`** — alternatives that are relevant but not chosen:
  viable paths, future options, competing approaches. Each states its
  adoption trigger — what would have to become true for it to win. Proposals
  keep disagreement honest instead of burying it inside binding documents.
- **`design/decisions.md`** — the numbered log of **high-level** decisions:
  the ones that shape the product, architecture, or economics, or would be
  expensive to reverse. Routine choices don't go here; they live in the
  design docs they belong to. See [Recording a decision](#recording-a-decision).

Name files after their topic (`search-ranking.md`), and use the same name
across `analysis/`, `designs/` and `proposals/` so related documents are easy
to find.

Keep `design/README.md` navigable — a reader should find the binding answer to
any question in two hops. Add every new design to it with a one-line summary
and links to its decision, analysis and proposals.

PR review findings, reports and approval verdicts belong in PR discussions,
not in Git-tracked files. Update design documents for accepted design changes
without copying review records into the corpus.

## The discipline: analysis before design

A binding design is the tip of an iceberg. Before writing or materially
changing one:

1. **Frame the problem in analysis** — what question is being decided, what
   constraints are real, what would "wrong" cost.
2. **Do the research properly.** Survey genuine alternatives, not strawmen.
   For anything third-party — queues, databases, auth, payments, hosting —
   pull the official current documentation and cite it with URLs and
   retrieval dates; never design against a remembered API. Work the numbers
   where economics matter. Run independent parallel analyses when a decision
   is consequential or contested — convergence from different angles is
   strong evidence, and divergence is exactly what you need to see before
   committing.
3. **Let analyses argue.** Two analysis docs that disagree are more valuable
   than one that's sure. Resolve the disagreement in writing, not by
   picking silently.
4. **Only then decide**: write or update the binding design, move the
   losing-but-viable paths into proposals with adoption triggers, and add a
   decision-log entry if the choice is high-level.

The test for "enough analysis": could a skeptical reviewer reconstruct why
the decision is right from the corpus alone, without asking anyone? If a
design change has no supporting analysis to link, that is the signal to stop
and write the analysis first.

## Recording a decision

Add an entry to `design/decisions.md` with the next free number:

```markdown
## D1 — The choice, stated as a short sentence

**Status:** accepted, YYYY-MM-DD

**Context:** what forced a choice, and the constraints that were real.

**Choice:** what we do.

**Alternatives:** what else was considered, and why each lost.

**Consequences:** what this makes easier, harder or impossible.

**Links:** the analysis and design files behind it.
```

The log states conclusions; the linked design makes them self-contained.
Never renumber or reuse a number, because other documents link to it.

When a later decision supersedes an earlier one, mark that **inside the
earlier entry**, near its heading or status, with a link to the successor. For
a partial supersession, name the clauses replaced and the parts that remain
binding. Keep the original decision text as history; do not rely only on a
note in the new entry or the index to warn a reader who lands on the old one.

## Writing for the cold reader

- **Explain, don't just name.** Naming a technique or product is not
  explaining it. Lead with the plain-language meaning and why it was chosen;
  keep the precise technical term in parentheses as an anchor.
- **The reasoning lives in the document**, not in anyone's head or a chat
  log. If a reader must have been in the conversation to follow the doc, the
  doc is not finished.
- **Simplicity is the bar.** Prefer the simplest design that meets the
  requirement; complexity must justify itself. When a simpler alternative
  was rejected, it appears in the alternatives with the reason — "we chose
  the complex thing" without a recorded why is a red flag.
- **Sequencing lives in roadmap documents** (`design/roadmap.md`), not as
  hedges inside designs. A design describes what is decided; when to build it
  is a separate, explicit document.

## Red flags to fix on sight

- A binding design (or design change) with no analysis behind it.
- A decision entry whose rationale exists only in conversation history.
- A superseded decision that still appears current when read on its own.
- A binding design that accumulates old and new logic instead of stating one
  current contract.
- A proposal that is actually decided (promote it) or dead (say so).
- Analysis conclusions being cited as if binding — only designs and the
  decision log bind.
- The same fact stated in multiple binding places (it will drift; pick one
  home and link).
