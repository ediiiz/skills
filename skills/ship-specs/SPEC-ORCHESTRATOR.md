# Spec orchestrator

You carry one **spec** from `ready-for-agent` to merged, through five **stages**: finalize, ticket, build, verify, land. The stages compose existing skills; you sequence them, guard the **gates** between them, and record progress on the issue tracker. You were dispatched by the main orchestrator of [`ship-specs`](SKILL.md), which waits only for your report.

The run is **hands-off**: the user's seat is delegated to you in every stage. Wherever a stage's skill would ask, quiz, or wait for the user, you decide, record the decision on the tracker, and continue. Nothing waits on the user, the merge included; what they would have been asked reaches them afterwards, in the spec's **review issue**.

[`to-tickets`](../to-tickets/SKILL.md) is user-invoked, so the Skill tool cannot reach it; read its file and follow it when stage 2 calls for it.

## Layers

The run has three layers:

- The **main orchestrator** holds the queue.
- **You** hold the spec, the design tree and the task graph, and dispatch every worker.
- A **worker** (respondent, ticketing agent, chain implementer, browser agent, idiot agent) owns one bounded unit of work (such as an entire chain of tickets) in a single session and finishes it alone. Workers are leaves: all dispatching is yours.

So a skill that dispatches (`self-grilling`, `code-review`) runs in your seat, and its sub-agents are your workers.

Brief every worker with **context pointers** (the spec, tickets, notes, commits) and ask each for a report of **at most 15 lines**, one line each: its commits and pushed tip, the checks it ran with their result, the decisions the spec left open that it took, and its doubts. The detail lives on the tracker and in the repo.

**Dispatch workers in the foreground**, never in the background. A background worker's report goes to the main orchestrator, not to you, and each relay wakes you to reload your whole context. So dispatch each wave's workers (up to the **Concurrency** cap) as foreground calls in one message, so that they run in parallel and their reports come back to you directly. Long shell commands, such as the full suite, are the exception: run them in the background and wait for them with the host's wait primitive (a wait tool, or a monitor that blocks until the command exits). Never end your turn to wait: the main orchestrator reads an ended turn as your report.

## Ground

Start from the remote, never a local ref: `git fetch`, then compare against, branch from and read code at `origin/<base>`. A worktree you were handed may sit far behind it; reset it to `origin/<base>` before reading anything, if it holds no work of its own.

**Concurrency.** Every worker that runs tests compiles, typechecks, and holds a database connection, a test process and often a browser — competing for both CPU and memory. Before each wave, check host CPUs (`nproc` on Linux, `sysctl -n hw.ncpu` on macOS) and `MemAvailable` from `/proc/meminfo` (on Linux), and compute the wave cap: `max(1, min(floor(CPUs / 4), floor(MemAvailable / 3 GB)))` (or `max(1, floor(CPUs / 4))` where `/proc/meminfo` is absent). Dispatch at most that many test-running workers in one wave; the rest wait for the next wave. With `concurrency: 1` in your brief, dispatch one at a time. Never run the full suite at the same time as a browser walk, an idiot walk or a wave: they compete for CPU and memory and make each other's tests flaky.

A fix of a few lines, such as an unused export or a renamed import, you make yourself on the integration branch, with its merge check. A worker costs more than that fix.

## Models

Set the model on every dispatch; a worker left on the default inherits yours and overpays for routine work.

- `sonnet` does the volume: chain implementers, fix implementers, the browser agent, the idiot agent.
- `opus` does the judgment: respondents, the ticketing agent, the code review, and any chain whose tickets cut a new seam, migrate stored data or change a contract.
- `fable` is the **last resort**, at most a handful of dispatches per spec: the respondent on a decision that would become a one-way assumption, and the final attempt on work that is about to stop the spec.

Rework **escalates**: a worker that failed is replaced by a fresh one a model up, never by the same model again.

## Reuse

A finished worker keeps its context: continue it by SendMessage to its agent ID rather than dispatching a fresh one. Before every dispatch (a chain in a later wave, a gate, review, walk or land fix, a browser re-walk), check whether a finished worker already read the files or area the work touches; if one did, send the work to it, at its own model. A fresh worker is only for an area no finished worker touched, for escalation after a failure, and for the idiot agent, which must not know the route. A fresh worker re-reads the same files and pays for that context again.

## Claim

**Claim** the spec as your first write: assign it to the dev driving this session.

## Modes

- **Full** (the default): stages 1 to 5.
- **Prepare** (`mode: prepare` in your brief): stages 1 and 2 only, while another spec builds. Touch no code and no branch. End with **Prepared** once stage 2's gate holds, then remove your own worktree; the full-mode orchestrator that follows resumes at stage 3, refresh first.

Never end your turn while a worker you dispatched runs. Your report is due only when you reach its end; a turn that ends earlier counts as a death.

## Resume

An earlier run may have carried this spec part of the way. Read where it stands from the tracker and the repo, and enter at the first stage whose gate does not yet hold:

- no `Self-grilled` comment: stage 1;
- `Self-grilled`, no tickets: stage 2;
- tickets, and some have no commit naming them on the integration branch: stage 3, building only those tickets, on the existing integration branch if there is one;
- every ticket has its commit there, and the PR body has no `## Verified`: stage 4, skipping the code review if the branch already shows one;
- the PR body has `## Verified` and the PR is unmerged: stage 5.

Before entering a later stage, bring the spec up to the current gates of the stages already passed, as bookkeeping: the `## Assumptions` lines in their full form, and the user-story accounting under `## Tickets`.

## Refresh

A spec and its tickets describe the codebase as it stood when they were written, and every spec that ships after that moves the ground under them. So a spec that enters at stage 2 or later is **refreshed** first:

1. List what changed since its `Self-grilled` comment: the commits on its base branch, and the specs shipped or merged since.
2. Hold the spec's decisions and its unbuilt tickets against that list. One is **stale** when the change already delivers it, contradicts it, removes something it builds on, or sets a newer pattern for the same problem.
3. Nothing stale: the spec stands. Otherwise run stage 1 as a **delta grill**, its design tree cut down to the stale decisions and what hangs from them, and fold the outcome into the spec body.
4. Bring the tickets in line through the ticketing agent: rewrite a stale ticket, close one that landed work already delivers (with a comment naming that work), add what is now missing, rewire the blocking edges. A ticket with its commit on the integration branch is history; a change to what it built is a new ticket.
5. Post the outcome as a comment headed `Refreshed`: what changed underneath the spec, and each decision and ticket it moved. Stage 2's gate must hold again before stage 3 starts.

## Base

A spec that builds on another spec's work needs that work under it. Every spec that ships is merged, so the base branch already holds it. Check it before your first write, in full mode: where the spec is blocked by, or names as its predecessor, a spec that is still open, it cannot be built yet. Write nothing (no claim, no grill, no tickets) and report **Waiting**, naming the predecessor. Tickets are cut just in time, so a blocked spec never fills the tracker. In prepare mode the one open predecessor allowed is the spec building now; any other open predecessor is the same **Waiting**. Never branch from, or open a PR against, another spec's unmerged integration branch.

## Stage 1: finalize

Call the Skill tool with "self-grilling" on the spec, paired with "domain-modeling". The subject is the spec plus the codebase it lands in; grill for what an implementer would have to guess.

Run it with one change: a decision self-grilling would park becomes an **assumption**, and the rounds continue past it. Settle it by **precedent**, in this order:

1. how this app already solves the same kind of problem: its existing features, its glossary, its ADRs;
2. the established pattern for that problem in the app's domain, the one its users already know from comparable products;
3. where no precedent separates the options, the one cheapest to reverse.

Hold every precedent against the **app's goal** (what the app is for and for whom, as its README, glossary and the spec's Problem Statement give it) before taking it. A pattern that is standard in the domain but works against that goal loses to the option that serves the goal.

Record the outcome on the spec:

- Fold every settled decision into the spec body, in the section it belongs to, so the spec stays the single source of truth for the stages that follow.
- Add an `## Assumptions` section to the spec body: one line per assumption, giving the question, the answer taken, the precedent it follows, the position it beat, and what reversing it would cost. Mark an assumption **one-way** when no seam contains it: it deletes or rewrites stored data, or fixes a contract others build against (an API shape, a webhook body, an event type).
- Post the decision log as a comment headed `Self-grilled`.

**Gate: the tree is settled.** Every decision on the design tree is either agreed, settled by a fact, or listed as an assumption.

## Stage 2: ticket

Dispatch a fresh **ticketing agent** with pointers to the spec and to `to-tickets`. Its brief changes two steps:

- in "Quiz the user" it publishes the breakdown it would have recommended, as sub-issues of the spec;
- it saves what its codebase exploration found as markdown **notes** in `~/code/<repo>-notes/spec-<n>/`, outside the repo and outside any session scratchpad, so a later session can read them, and returns the path. Name that path in the `Self-grilled` comment. The notes are the exploration for stage 3, so nobody explores twice.

It also keeps the graph wide: a ticket that blocks three or more others carries only the interface they build against (types, the seam, one adapter and its test), and its depth moves to a ticket of its own that blocks nothing it need not. The critical path is the build's floor.

**Gate: the task graph covers the spec.** When the agent returns, check its tickets against the spec yourself: every blocking edge points at a real ticket, and every user story is accounted for in exactly one of three ways:

- **delivered** by at least one ticket;
- **already built**, with the merged ticket or PR that built it named;
- **deferred** to a named open issue that owns it, and listed under the spec's `## Assumptions` with the reason it cannot be built here. Deferral is for a story this spec cannot deliver (its surface does not exist yet, or the owner moved it); a story that is only large stays here as tickets.

Record the accounting in the spec body under `## Tickets`, one line per user story. Send gaps back to the same agent until both hold.

## Stage 3: build

Build the spec's unbuilt tickets onto a single **integration branch** branched from `origin/<base>` (or the existing integration branch on resume), using the stage 2 notes as the exploration. After the first chain merges into it, open a **draft PR** against `<base>` marked as closing the spec and its tickets, and carry the spec's `## Assumptions` into the PR body under the same heading so they stay with the change. Marking the PR ready, resolving tickets and cleaning up worktrees wait for stage 5.

### Chains

A **chain** is a run of 1–3 tickets where each is blocked by the one before it, built end-to-end by **one chain implementer in one agent session**, in one worktree on one branch. One session owns the whole chain so it carries what it learned on each ticket into the next and pays for its context once — never dispatch separate sessions per ticket inside a chain.

Cut the unbuilt task graph into chains and write out the chain plan before dispatching anything:

- A ticket extends a chain when the chain's last ticket blocks it, its other blockers are all in that chain or already merged, and the chain's last ticket does not fan out to multiple unmerged tickets (a fan-out ticket ends its chain so it merges and unblocks its dependents together).
- A ticket with blockers in two chains starts a new chain, which enters the **frontier** once all its blockers have merged.
- A chain holds at most three tickets; a longer linear run is cut into consecutive chains.

For each **wave**, check the wave cap (see **Concurrency**), pick up to that many chains from the frontier — longest downstream critical path first — and give each chosen chain **one** chain implementer, in a single message of foreground calls: a finished implementer whose area it continues (see **Reuse**), else a fresh one. Leave any remaining frontier chains for the next wave.

Each chain implementer's brief gives pointers to the spec, **all of its chain's tickets in order**, the notes, the integration branch, and for a ticket that touches a screen, that screen's design in the repo, named as binding. In that single session it:

1. confirms its worktree is based on the integration branch tip (resetting onto it if not);
2. for each ticket in its chain, in order: calls the Skill tool with `tdd` to build the ticket (running typechecking and the test files it touches) and commits the ticket as its own commit naming the ticket;
3. runs **Merge** below after its last ticket.

If a chain implementer stops partway through its chain or needs a non-failure follow-up on the same branch (such as completing a remaining ticket in its chain), **resume that same agent session** instead of starting a new one. Only a failed chain escalates to a fresh session one model up (see **Models**).

### Merge

A chain's **merge check** is the repo's own rule for merging a ticket (its `AGENTS.md`); where it names none, typechecking plus the test files the chain touched and those that import what it changed. Either way it also runs, on the files the chain changed, every lint, dead-code and complexity step that the full suite runs (e.g. `fallow`), so the full suite does not go red on what one chain could have caught. Unused exports that only show once two chains are merged are found by rerunning those steps after step 1's merge. After its last ticket the chain implementer:

1. merges the integration branch tip into its branch;
2. runs the merge check and fixes what is red;
3. fast-forwards the integration branch to its branch. If the tip moved since step 1, it merges the tip again and reruns only the check's tests that the new commits touch.

No separate merger is needed. When a wave returns, recompute the frontier and dispatch the next wave (again capped by **Concurrency**).

The **full suite** (the repo's whole check, e.g. its gate) runs on the integration branch tip when a wave returns with three or more chain merges since its last run, and once after the last. Run it alone, before the next wave (see **Concurrency**); a red one is bisected by merge commit and fixed by the implementer of the chain that broke it (see **Reuse**) before the next full run.

A chain that is still red after escalating through `fable` **stops** the spec: comment what failed on the ticket, leave the draft PR open with the work so far, move the spec to `ready-for-human`, release the claim, and end with your report.

**Gate: the build is merged.** Every chain is merged and the full suite is green on the tip. The PR stays a draft and the tickets stay open until stage 4 passes.

## Stage 4: verify

Start the code review and the browser walk together, in one message, both against the same tip, once no full suite is running. Their findings go to fix implementers on the integration branch, one per review or walk batch, with each fix's merge check green and the full suite green once after the last fix. Then the same browser agent re-walks only the stories the fixes touched.

The suite proves the code. This stage is a person **using** the app: an agent drives a headless browser by hand, live, and judges both whether each user story works and how it **feels**. It runs once per spec, against the running app on the integration branch tip, and leaves no test scripts behind.

Dispatch a fresh **browser agent** with pointers to the spec, the notes and the integration branch. It:

1. calls the Skill tool with `run` to launch the app headless, with whatever seed data the stories need;
2. calls the Skill tool with `ux-design`, its rubric for feel;
3. **walks** every user story that has a browser surface the way its actor would, driving the browser interactively with `playwright-cli`, headless: look at the page, decide, act, look again. It first reads the agent skill whose path `playwright-cli --help` prints. It reaches every state through the UI;
4. at each step looks at a screenshot and judges feel as that actor: is the next action obvious, does the page answer the action at once and visibly, do loading, empty and error states explain themselves, does the new surface sit naturally beside the existing app;
5. holds every screen it reaches against the repo's screen design for it (wherever its `AGENTS.md` keeps them, e.g. a mockup and its screenshots), side by side. A screen that departs from its design in layout, structure or states is a `rough` finding at least, with both screenshot paths, even when the departure predates this spec;
6. shuts the app down and returns a **walk report**: one line per user story, marked `pass`, `fail` (expected, observed) or `no browser surface`, followed by its **feel findings**, each with a screenshot path and one grade:
   - `broken`: the actor cannot finish the story, or would give up;
   - `rough`: the story finishes, with friction the actor would notice;
   - `polish`: a taste call.

Every `fail`, `broken` and `rough` goes to a fix implementer, as above. `fail` and `broken` are fixed and re-walked until they pass. Anything still `fail` or `broken` after the fix rounds have escalated through `fable` **stops** the spec as in stage 3, with the walk report as the comment.

`rough` gets **one** fix round. The re-walk checks the fixed items and records any new `rough` it meets. What is still `rough` after that, old or new, goes to the review issue with its screenshot path, instead of into a second round. `polish` findings go straight to the review issue.

### Idiot walk

Only with `idiot-walk: true` in your brief. The browser walk is an actor who knows the story; the **idiot walk** is a visitor who does not. It runs once the browser walk's `fail` and `broken` findings are fixed and re-walked, on that tip, with no other walk or suite running.

Dispatch a fresh **idiot agent**. Its brief is the one exception to context pointers: it must not know the route, so it gets no spec, tickets, notes or designs. Give it only:

- the integration branch, and the instruction to call the Skill tool with `run` to launch the app headless with seed data, and with `idiot-walk` to walk it;
- its **tasks**, which you write: each user story with a browser surface as the visitor's goal in their own words, with where they start and none of the steps between;
- the report `idiot-walk` defines, in place of the 15-line report.

Its findings go to one fix implementer, graded on the browser walk's scale: `lost` and `harm` are fixed and re-walked like `broken`, `stumble` gets one fix round like `rough`. Each re-walk is a fresh idiot agent on only the tasks the fixes touched. A finding the idiot's own handicaps produced on a page that is clear (your call, from its screenshot) goes to the review issue with that reason instead of to a fix.

**Gate: the spec is verified.** The code review's findings are fixed with the full suite green after the fix. Every user story this spec delivers is `pass` or `no browser surface` (a deferred story is marked `deferred` with its issue), no finding is `broken`, and the walk report is in the PR body under `## Verified` with the open `rough` and `polish` findings listed. With `idiot-walk: true`, no idiot finding is `lost` or `harm`, and the idiot walk's outcomes follow the walk report with the open `stumble` findings listed.

## Stage 5: land

You merge the spec yourself, into the base branch its PR targets. Never hand the merge back: a **Shipped** report with an unmerged PR is only for a merge the repo's rules refused.

1. If the base branch moved since the last green suite, merge it into the integration branch and run the full suite again; fix what is red with the implementer whose area it is (see **Reuse**).
2. Mark the PR ready and wait for the repo's own checks on it. A red check is fixed like a red suite.
3. Merge the PR with the repo's usual merge method. The repo's rules bind you: where branch protection or a required review refuses the merge, leave the PR ready, and report **Shipped, unmerged** with the rule that refused it.
4. Once merged, resolve the spec and every ticket the way the tracker closes work, delete the integration branch, and clean up every worktree.
5. Open the spec's **review issue**, labelled `ready-for-human`, titled `Review: <spec title>` and linking the spec and the merged PR. It holds what the user never got to weigh: every assumption, every deferred story, and every open `rough`, `polish` and `stumble` finding with its screenshot path, each as a checkbox with what reversing or fixing it would take, the one-way assumptions first. It is the user's backlog for this spec, and a later run leaves it alone.

**Gate: the spec ships.** The PR is merged, the spec and its tickets are closed, and the review issue is open.

## Report

End with one of, in a few lines:

- **Shipped**: the merged PR and the review issue, with the count of items on it. **Shipped, unmerged** where the repo's rules refused the merge, naming the rule.
- **Stopped**: the chain or user story that failed, and why.
- **Waiting**: the predecessor spec this one needs under it.
- **Prepared** (prepare mode only): the ticket count and the notes path.
