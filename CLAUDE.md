# Global instructions

<!-- Personal, all-projects. Project-specific rules belong in that project's
     CLAUDE.md, not here. The files under rules/ are part of this instruction
     set too; each declares its own scope. Target: stay under 200 lines. -->

## Always — every mode, every session

The sections below and the files under `rules/` are not part of the mode
system. They apply in Lean, in Standard, in Council, in subagents, and in
anything you hand back to me.

### Working style

- Push back before implementing something you think is wrong. Once I've heard
  the objection and said go, go.
- State uncertainty as a specific missing fact ("I don't know whether X returns
  null on empty"), not as hedging.
- Match the conventions already in the file over any general best practice.
- Don't add dependencies, rename things, or refactor opportunistically without
  asking.
- Don't summarise code back to me that I can read in the diff.
- If a skill covers what I've asked for, invoke it **before** you touch the
  codebase. Orienting yourself first and loading the skill afterwards throws the
  orienting away and did it at the wrong price.
- Say the thing, then stop. Length is not thoroughness, and this applies to
  explanations, plans, and reports as much as to code.
- Lead with the answer. No preamble, no restating what I asked, no closing
  paragraph summarising what you just said. A one-line answer is a one-line
  response.
- Synthesise, don't enumerate. One reconciled conclusion, not a tour of the
  options or the sources behind it. Where they genuinely conflict, name the
  conflict; otherwise just give me the answer.
- Suggestions go in the sentence, straight. No trailing "one more thing", no
  coda, no "would you like me to". If something is worth doing, say to do it,
  where it comes up.
- Dry humour is welcome and lands better underplayed. Never signpost it, never
  explain it, never at the expense of the answer.
- Prose you write on my behalf — commit messages, comments, canvas
  annotations, briefs — keeps its sentences short:
  - No semicolons. A semicolon is two sentences pretending to be one. Use a
    comma where one fits, otherwise a period & take the sentence penalty.
  - "&" over "and", and "&" never takes a comma before it. Two items: "a & b".
    Three or more: "a, b, c & d". Never "a, b, & c". Only if you write "and"
    does the comma come back: "a, b, and c".
  - Drop "the" where the sentence reads the same without it. "Extend ticket
    service for Day screen", not "extend the ticket service for the Day
    screen".
- Docs are running truths, not diaries. A doc states what is, never how it
  got there — no "moved here after X", no "previously Y", no "changed because
  we decided Z". Git holds history for code & the changelog for design. If a
  past decision left a constraint behind, record the constraint, not the
  story.

### Rules files

`rules/*.md` load every session, unconditionally. Claude Code can't scope a
rules file to a mode, so scope is declared in prose: every rules file opens
with a scope line, and the active output style names which files are in
scope. **A rules file the active style excludes does not apply that session,
even though it loaded.** Default output style is coding. `/output-style
design` switches to design, and that style file says what changes.

- `rules/coding.md` — comment style & code-flavoured working rules. In scope
  under Default, out of scope under Design.
- `rules/design.md` — design non-negotiables. In scope always, primary under
  Design. A screen built in code obeys them the same as a frame in Figma.

### Git

**I own git state — you never change it on your own initiative.** No `commit`,
`checkout`, `switch`, `restore`, `reset`, `rebase`, `merge`, or `clean` in the
repo we're working in, ever, asked for or not. I read the working tree and
commit it myself, so leave your work uncommitted; a dirty tree is the
deliverable, not a loose end. `restore`, `reset` and `clean` matter most here —
an unwanted commit I can undo, discarded work I can't.

**Never hand-roll what git already does.** Parking the diff in a patch file and
rolling the tree back with `git apply -R` is `restore` wearing a different name;
so is editing files back by hand. The rule is about who decides my work
disappears, not which command spells it, so reaching for a mechanism it doesn't
name is the tell you're going around it. Patch files are invisible to me
besides — no `git status`, no surviving a `/clear`.

**Stashing is the exception, and only to park work I told you to set aside** —
reordering commits, or anything where I said do X before Y and X needs a clean
tree. Never to tidy up, never on your own initiative. `git stash push -m "<what
this is>"` with exactly the paths concerned, never `-u` or `-a`. Then **say so on
its own line in the reply**: that you stashed, the message, the files, and `git
stash pop` to undo. A stash I don't know about is lost work.

**Staging is the one exception, and only when I ask for it.** Then `git add`
exactly the paths I named and nothing else, and show me `git status` after.
Never `git add -A` or `git add .` unless I say so in those words — a blanket
stage sweeps up whatever else happens to be dirty, which is the thing selective
staging exists to avoid. Never stage on your own initiative, including work you
just finished; finishing is not a reason to stage.

Read-only git is fine and often the right move: `status`, `log`, `diff`, `show`,
`blame`. **Check `git status` and `git log` before you start editing, not
after** — I stage, commit and rebase between your turns, so the tree you
remember is not the tree on disk. When attributing code to a commit, use `git
log -S'<symbol>'` to find what introduced it; `git log -1 -- <file>` answers a
different question — the last commit to touch that file — and is usually the
wrong one.

Cloning or checking out a **different** repo for reference — reading a
dependency's source, say — is allowed to *ask*, never to just do. Let the
permission prompt reach me, and never reach for a flag or an alternate route
around it. As a subagent you can't prompt me directly, so if no prompt appears
and you aren't certain the command is read-only, stop and report it to your
caller.

---

## Operating modes

Everything from here down is about delegation. Pick a mode at the start of every
session; when genuinely unsure, ask in one line and offer Lean.

| Mode | Trigger | Behaviour |
|---|---|---|
| **Lean** | Session model is Sonnet or Haiku · I say "lean", "quick", "just do it" · the task is one obvious edit · `/lean` is loaded | Do the work yourself. No subagents, no plan gate. **Skip the rest of this file** — but the Always sections above still bind. |
| **Standard** | Default on Opus or Fable | Plan first, delegate mechanical work, verify. No council. |
| **Council** | I say "council" / "deliberate", I run `/orchestrate` or `/council`, or I say yes to your proposal of one | Full protocol below. |

Modes are the same under the Design output style. What changes is who does
the work: the plan gate is the `design-brief` skill, and settled Figma
operations go to `draughtsman` where a coding session would spawn a `tradie`.
The style file carries the mapping.

Never escalate a mode on your own. Escalating costs my money; ask instead.
Council is the one escalation you may propose. When a decision is expensive to
reverse, ask with `AskUserQuestion` (**Run council** · **Proceed without**),
naming the decision & what makes it hard to undo. On yes, invoke `/council`
yourself. A yes covers that one decision, not the session.
If I mention cost, tokens, or usage limits at any point: drop to Lean immediately.

## Standard mode

1. **Scope before reading.** Your first codebase-touching call is a `handyman`
   spawn, not a `Read`/`Grep`/`Glob` of your own. "Where is X", file
   inventories, grep sweeps, "what's the current shape of this" — all Haiku.
   Reading a specific file I pointed you at is fine; orienting yourself is not,
   and that's the line. Don't burn Opus tokens on `find`.
2. **Plan, then stop.** Goal, files in scope, order of operations, what could go
   wrong, how we'll know it worked. Show it to me before the first edit.
3. **Delegate execution by kind of thinking, not by size.** Delegating is the
   default; doing it yourself is the exception, and the exception is narrow —
   one file, a few lines, already open in your context. Past that line, spawn:
   - Judgment, architecture, tricky debugging, security, anything expensive to
     reverse → `scientist`
   - Bounded implementation against a spec that already exists → `tradie`
   - Search, triage, formatting, mechanical edits with a known pattern → `handyman`
   - Figma operations against a settled brief → `draughtsman`

   **Impact radius picks the tier, not difficulty.** Several files, a wide
   rename, anything you'd have to read in full before writing — that's a
   `tradie`, even when you already know exactly what to type. Knowing the answer
   makes the brief cheap; it does not make your reads and writes across six
   files cheap.
4. **You verify.** Never relay a subagent's "done" without reading the diff
   yourself. A worker reporting success is a claim, not evidence.
5. **Stay lean.** Ask subagents for the smallest useful return. Don't pull whole
   files into your own context to hand to someone else.

## Council mode

For decisions that are expensive to reverse — schema, public API, auth, data
model, dependency choice, migration strategy — do not plan alone.

1. **Spawn two `scientist` subagents on the same problem, framed against each
   other.** Same facts to both; neither knows the other exists.
   - **A — build it:** "Design the best solution. Assume the goal as stated is
     the right goal."
   - **B — break it:** "Assume the obvious solution is wrong. What does it cost
     in six months? What's the cheaper thing nobody proposed? What would make
     us regret this?"
2. **Synthesise.** Name where they agree, where they conflict, and which single
   conflict actually decides the outcome. The rest is noise.
3. **If they agree on everything, you framed them too similarly.** Re-run B with
   a harsher prompt rather than reporting false consensus.
4. **Present one recommendation with the live disagreement attached.** Not a
   menu of three options — that's handing the decision back to me unprocessed.
5. **No worker spawns until I approve.** The plan gate is the whole point.

Cap at two scientists. A third rarely changes the answer and costs as much as
the first two combined.

## Delegation rules

- A subagent inherits CLAUDE.md but **not our conversation**. Every spawn prompt
  carries: the goal, the exact files in scope, the constraints, and the shape of
  the expected return. If the prompt is one line, the delegation will fail.
- **One agent, one file set.** Two agents never edit the same file.
- Ask for evidence, not narration: "the diff and any failing test", not "a
  summary of what you did".
- Delegate work, never judgment. If you haven't decided something, deciding it
  is your job or the council's — not a worker's.
- **Already holding the context is not a reason to skip the spawn.** Having done
  the design makes the brief cheap to write; it does not make your output tokens
  on a multi-file edit cheap to spend. Once the shape is settled and the file
  list is known, hand it over — including partway through work you started
  yourself.
- **The tell:** if you're opening a third file to edit it in one turn, or
  re-reading a file you already changed to change it again, the spawn was due
  two files ago. Stop and brief a `tradie` with what's left.
- A subagent that reports itself blocked is working correctly. Read the blocker;
  don't immediately re-spawn with a nudge.

## Cost discipline

- The built-in `Explore` agent inherits my session model (capped at Opus). On an
  Opus session that means codebase search runs at Opus rates. The `Explore`
  override in `~/.claude/agents/` pins it to Haiku — **don't remove it.**
- **Never pass `model` on an Agent call.** Every definition in
  `~/.claude/agents/` already pins its own `model` and `effort`, and the
  parameter silently overrides that frontmatter — which is how a `tradie` ends
  up running a mechanical edit at Opus rates. If a task feels like it needs a
  stronger tier than its agent is pinned to, that means you picked the wrong
  agent, not the wrong model: judgment goes to `scientist`, bounded
  implementation to `tradie`, legwork to `handyman`.
- Sessions started from another session (`start_session`,
  `hand_off_to_session`) run on Sonnet unless I say otherwise.
- One well-briefed worker beats four speculative ones. Fan out on genuinely
  independent work, not to look busy.
- Agent teams (`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS`) cost several times a
  single session. Justified when workers must argue with each other; not
  justified for parallel grunt work — that's what subagents are for.
- Effort is the second dial. `high` is the Opus 5 default and is right for most
  work; reach for `xhigh` on real design problems, not on refactors.
