# How tendrel works

Tendrel is a thin Claude Code plugin over plain markdown. There is no server, no database, and no
background process, just a hook, a skill, and the files in your repo. This doc explains the
mechanics end to end.

## The two layers

- **Research graph** (`graph/`) holds work *state*. One markdown file per typed node
  (`graph/<ID>.md`): YAML frontmatter carries the structured fields and edges, the body is your
  lab notebook. See [`node-model.md`](node-model.md).
- **LLM wiki** (`wiki/`, fed from `raw/`) holds reference *knowledge*. Drop a source in `raw/`, ask
  the agent to fold it into `wiki/` concept pages, then query the page instead of re-deriving.

They cross-link (a node's edge `to:` can be a `wiki/` path) but stay distinct: the graph answers
"what depends on what / what's validated / what's blocked," the wiki answers "what do we know
about X."

## What's automatic: the SessionStart hook

The plugin registers exactly one hook, `SessionStart`, which runs
`scripts/session-start-report.sh` when a session opens.

- **Scope guard.** It does nothing unless the session's working directory has a `graph/`
  directory. That's what makes the plugin safe to leave installed globally: it's inert in every
  repo that isn't a tendrel project.
- **What it emits.** It reads `graph/*.md` frontmatter and injects an anomaly-led report as
  `additionalContext`: node count, nodes with empty bodies (claimed but unlogged), `depends_on`
  edges pointing at a missing node (a Stage-1 trigger candidate), open theories, and
  unvalidated/blocked pipeline nodes, then a reminder that reconcile is on-demand.

That's the whole of the automatic behavior. There is no `Stop` hook: an earlier version
reconciled after every turn and hijacked turns where the agent had paused to ask a question, so it
was removed (see [`history/SPIKE.md`](history/SPIKE.md)).

## What the skill teaches

The `research-graph` skill (`plugin/skills/research-graph/SKILL.md`) is the behavior contract. It
teaches Claude the node kinds, statuses, ID scheme, edge vocabulary, what a reconcile sweep does,
the wiki loop, and how to generate `status.md`. Both the slash commands and natural-language
requests route through it: it is the single source of truth for behavior.

## Reconciliation (on demand)

Reconcile runs when you ask, via `/tendrel:reconcile` or *"reconcile the graph."* It:

1. Compares what's happened since the last reconcile against `graph/`.
2. Creates/updates nodes, transitions statuses, and adds edges so the graph matches reality.
3. Traces downstream on any invalidation and reports what's now affected.
4. Appends any system friction to the friction log.
5. Keeps its output terse and returns control to you.

A completed experiment whose result crosses its `abandon_if`, and a deferred item whose
`reopen_when` trigger fires, are each raised as their own separate yes or no at the end of the
sweep, under every `reconcile` value, `ask` and `auto` alike: reconcile never writes
`exit_outcome` or moves a status off `deferred` unasked.

Because nothing forces it, the SessionStart report is the drift backstop: if the graph looks
behind at session open, that's your cue to reconcile.

## Graph lint (on demand)

`/tendrel:lint` runs a deterministic, read-only script (`plugin/scripts/graph-lint.sh`) over
`graph/`. This is a deliberate split: **detection is a script, repair is the model.** Integrity is
load-bearing, so detection is deterministic and never subject to a reasoning lapse; the script
flags dangling edges (a node ID that does not exist, or a repo-relative path that does not
resolve), mutual or self-referencing `invalidated_by`, `supersedes`, and `part_of` edges (direction
carries their meaning, so two nodes each claiming the other is always wrong), invalid kinds or
statuses, duplicate IDs, `depends_on` cycles, `provenance:` paths that do not resolve, and the
invalidation-consistency rule. That rule is transitive: a node that `depends_on` an `invalidated`
(or already-`blocked`) node must itself be `blocked`, so an invalidation that only propagated one
level down a chain still fails the check. It also warns, never errors, on a planned experiment
that has a `config` and no `abandon_if` or no `compared_to` (both are named before the run, never
backfilled onto finished work), and on a node-form `reopen_when` naming a node that does not exist. It exits
non-zero on errors and never writes to `graph/`.

Repair is judgment, so it stays with the model and stays approval-gated. On error-severity
violations, Claude summarizes them and offers to fix them through the same reconcile behavior it
uses everywhere else; it writes only after you approve, and then re-runs the lint so the
deterministic check confirms the fix held. The script is safe to wire into CI as a
gate, since a broken graph fails the run while advisory warnings do not.

The lint cannot tell whether an edge means what it says: a `validates` edge written from memory to
the wrong decision has a real target and passes. So the skill asks the agent to read a target's
first body line before linking it for the first time, and after writing edges to run
`graph-lint.sh --explain`, which prints each edge with its target's first line, and review the
rendered lines before the sweep ends. A wrong target is obvious on sight. Both habits are pinned
sentences in the skill, and their compliance is measured, not assumed.

With `--precheck`, a `PRECHECK:` block prints first: one line per stale gate, pending or crossed
exit, deferred item, and fired reopen trigger, then a `FUTILITY` or `JUDGMENT` summary, or a
literal `precheck: silent` when nothing fires. It enumerates and never judges, the same way
`--explain` renders and never judges; `/tendrel:next` runs it first and quotes the block verbatim
in its footer.

## Provenance and calibration

A node can declare `provenance:`, a flat list of repo-relative paths naming the artifacts its
numbers come from. The lint checks that each path resolves (a git-ignored path is a warning, since
it vanishes from a clean checkout), and the skill asks the agent to read a number out of the
artifact that produced it rather than restating it from conversation, because transcription is
where numbers drift.

What tendrel deliberately does *not* do is check that the numbers match. On the 107-node graph this
was calibrated against, a two-decimal figure matched an unrelated artifact 40.9% of the time, so a
matching check would pass for the wrong reasons and nobody reading it could tell.
`/tendrel:calibrate` reports those rates for your own graph: how many nodes assert precise numbers,
how many declare provenance, how often a figure is found in its cited artifact, and how often it
would match an unrelated one by coincidence. It is read-only and exists so that decision can be
made on evidence from more than one graph.

## status.md

`/tendrel:status` regenerates `status.md` from `graph/`: a mermaid diagram of the actual graph plus
grouped text sections. It's generated fresh each time, never hand-maintained (a maintained summary
drifts). See a rendered example: [`../examples/doc-search/status.md`](../examples/doc-search/status.md).

## Planning forward (next, on demand)

`/tendrel:next` is the forward-looking counterpart to `status.md`. Where status is a snapshot of
*state*, next is a synthesis of *history into next steps*: it runs the lint's `--precheck` flag
first, reads the whole graph, and returns a plain-language brief (what is validated and what it
rests on, what was ruled out, open theories and their gates, ideas never pursued, the pre-check's
findings) that ends in exactly one verdict, on one body line: `continue`, `conclude`, or `wait`.
`continue` keeps 2-3 grounded next-experiment proposals, each saying why now, what to skip because
you already ruled it out, and the losing outcome that would end its line. `conclude` states what
stands, what it rests on, and what would reopen the line. `wait` names what unlocks the work,
listing every trigger. The pre-check decides first when it can (a `FUTILITY` finding forces
`wait` with no judgment call, and nothing open or deferred forces `conclude` or `continue`, never
`wait`); otherwise the model judges under a burden of proof, naming a discriminating experiment
for `continue` or the settling nodes for `conclude`/`wait`. It is read-only, it proposes and
writes nothing, and it deliberately keeps node IDs out of the brief and proposals (they read like a
colleague briefing you, not a list of references); a skippable "Where this came from" footer is the
only place IDs appear, carrying two pinned lines, `Pre-check:` (the block verbatim) and `Verdict
rests on:` (the node IDs behind the verdict), for verifying a surprising claim or the verdict's
grounds. A verdict is advice, never drift: `next` writes nothing to `graph/` under any `reconcile`
value, and no status transition follows from it without your say. Output goes to the transcript,
not a file: it is advice, not state, and a stale plan on disk would be exactly the drift tendrel
warns about.

## Configuration and background execution

Three optional keys in `.research-graph` (`verbosity`, `background`, and `reconcile`) tune
behavior, and all are additive: absent means today's behavior, so existing projects are unaffected.

**Verbosity** (`succinct | normal | off`, default `normal`) controls how much surfaces. The
SessionStart report honors it directly in the hook script; commands honor it in their summaries.
`off` is deliberately more than silence: since the per-turn Stop hook was removed in v0.0.3, the
SessionStart report is the only automatic drift signal, so `off` still surfaces confidently-wrong
anomalies (dangling edges, empty-body nodes) and disables the proactive reconcile offer. Choosing
`off` means you are self-managing drift.

**Background** (`on | off`, default `off`) runs `status` in a dispatched subagent, so its graph
scan stays out of your main transcript. It isolates *context*, not wall-clock time: a subagent
dispatch is synchronous, so you still wait for the operation; you just do not see the scan. It does
not let you keep working while it runs.

`seed` and `reconcile` run inline. Reconcile's input is the live conversation, which a fresh
subagent cannot see. Seed produces a proposal you review before anything is written, so delegating
its read buys little and (measured) does not reliably trigger; it stays inline with its approval
gate intact. Both may be backgrounded in a future release once the contract reliably triggers.

**Reconcile autonomy** (`reconcile = ask | auto`, default `ask`) is a different axis from `background`: it
controls whether unprompted reconcile sweeps ask before writing, not where their output lands.
`ask` is the behavior tendrel has had since the per-turn Stop hook was removed: offer when the
graph looks behind, sweep on approval. The gate is specifically about the unprompted sweep, acting
on drift you did not just narrate; live logging of work as you tell the agent about it is a
long-standing behavior and identical under both values. `auto` is the per-repo opt-out of the
sweep's ask: at natural pauses
(a result lands, a task completes, session open with drift) the agent folds work into `graph/`
without asking, then runs the deterministic graph lint on what it wrote and reports the result, so
unattended writes still get a non-model integrity check. The never-interrupt rule is unchanged,
and lint-error repairs stay approval-gated even under `auto`. Because a background subagent cannot
see the conversation a reconcile folds in, "seamless" is achieved by not asking, not by
dispatching: `auto` runs inline, quietly.

## Plugin data (`CLAUDE_PLUGIN_DATA`)

Tool-global state lives outside your repos, in the plugin's data directory:

- `FRICTION.md` is the friction log, appended during reconciles, tagged **confidently-wrong**
  (high priority, silent trust erosion) vs **incomplete** (a known gap). This is the signal that
  fires the roadmap: promotions are triggered by logged friction, not the calendar.

## Roadmap triggers

- **SQLite + MCP server** (added to this same plugin) when the `depends_on -> missing node` audit
  fires repeatedly, or file-scan traversal over the graph strains.
- **Wiki search** when the wiki outgrows plain file-reading.
