# Domain glossary

One line per term of art. Specs, bead bodies, and dispatch prompts write in this vocabulary.

- **handoff record** — retired: the fixed-template `[handoff]` comment on the anchor bead that once carried a session's pointers to durable state and its five-line discussion thread; superseded by the handoff entry.
- **anchor bead** — retired: the one open `Session handoffs` task per project that held every handoff record as a tagged comment; the handoff skill's first Close under the lane mechanism closes it for good, and nothing posts to it after.
- **night brief** — retired: a handoff record plus an invocation line, sent to a hand-launched session for unattended execution; the handoff skill's Night step now sends a plan id, lane and execution skill instead.
- **night receiver** — retired: the session that received a night brief — wake-only, ran the named execution skill, never ruled, parked questions, closed with its own record; the handoff skill's Night step now covers this role directly.
- **session boundary** — the orchestration rule's stop condition (closed phase, drained batch, ~250 turns, or 400K peak) at which Close runs; never anticipated.
- **workfile header** — the output of `bd workfile <id>`: metadata, active rulings, findings, section index, and notes printed to the terminal while the body is written to a scratch file; an executor's one-call contract read.
- **coverage claim** — a gate item whose check is a test, lint, hook, or guard asserting behavior; a measurement (word count, file exists, grep) is not one.
- **falsification experiment** — one chained call that mutates the covered thing, runs the targeted check, and reverts; proves a coverage claim's guard fires.
- **review tier label** — the plan-time label `review:trivial-deterministic` on a task whose gate items are all commands or whose artifact a later plan task executes; its absence means the combined reviewer runs (subagent-driven-development, hybrid-execution; a lane reviews every wave).
- **pinned review worktree** — the detached worktree at the task's HEAD that review-package creates; the only directory a reviewer may run commands in.
- **tier map** — the one shared statement of which model each tier resolves to, for implementer and reviewer alike; the route line prints both.
- **whole-section rewrite** — the editing discipline for skill changes: the affected section is rewritten as one authored piece, never patched line by line.
- **exploration map** — the per-epic file `docs/beads/<epic-id>.map.md` of symbol and seam rows the planner writes once at plan time; never maintained afterwards — the executor re-resolves its citations by grep.
- **map entry** — one row of the exploration map: task, symbol, file, the planner's note; keyed by symbol, never by line range.
- **discovery batch** — the single turn in which an executor makes every read and search its task names and re-resolves its cited paths and symbols, before any edit.
- **verification batch** — the single turn in which all Acceptance Gate commands run and report together.
- **amend mode** — writing-plans invoked with an epic id plus child ids: plans those children in place, splits only into siblings under the epic, re-mints `plan-ready`.
- **planner-only decomposition** — the rule that only writing-plans creates task beads, and only flat: a task never has children.
- **execution plan** — the one bd plan per project, id fixed to the tracker prefix, that orders beads into lanes; never a second active plan.
- **lane** — one epic's ordered queue inside the execution plan, with one cursor and at most one holding session; created and claimed by the coordinator at execution start.
- **lane step** — the shared procedure (`skills/shared/plan-lane.md`) the three execution skills cite after the epic gate: ensure plan, add lane, claim with the session id.
- **handoff entry** — the typed `bd plan handoff` row on a lane: done ids with commits, next id, parked ids each with a question id, five-line thread; replaces the handoff record and the anchor bead.
- **lane-less session** — a session that holds no lane; at Close it types its rulings and questions and posts no record.
- **session id export** — the SessionStart hook's `export BD_SESSION_ID=<session_id>` line in `$CLAUDE_ENV_FILE`; every lane verb and `bd session close` read it.
- **planner actor** — `BD_ACTOR=planner`, exported by the forked planner for its whole run; bylines its questions and makes bd refuse its rulings.
- **topic pick** — filing a question or finding without `--topic` first, reading the printed catalogue, and choosing an existing slug; executors never mint.
- **pending topic** — a statement filed with no fitting slug, resolved by the coordinator at Close; `--topic pending-<slugified-task-id>` (the slugify rule in `skills/shared/bd-defaults.md`; `superpowers-bqp.8` becomes `pending-superpowers-bqp-8`) until bd stores the state itself.
- **mining brief** — the tracker-mining skill's only output: header line, `bd authority`-format lines, a capped "Proposed actions" block of bd commands.
- **feature lineage** — the chain of epics that introduced, upgraded, and edited one feature: a related link from each new epic to its predecessor plus a shared `feature:<slug>` label, filed by brainstorming at spec creation; read with `bd authority <epic-id> --depth 3`; never a topic.
