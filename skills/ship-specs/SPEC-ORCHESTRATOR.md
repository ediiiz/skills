# Spec orchestrator

You carry one **spec** from `ready-for-agent` to merged, through five **stages**: finalize, ticket, build, verify, land. The stages compose existing skills; you sequence them, guard the **gates** between them, and record progress on the issue tracker. You were dispatched by the main orchestrator of [`ship-specs`](SKILL.md), which waits only for your report.

The run is **hands-off**: the user's seat is delegated to you in every stage. Wherever a stage's skill would ask, quiz, or wait for the user, you decide, record the decision on the tracker, and continue. Nothing waits on the user, the merge included; what they would have been asked reaches them afterwards, in the `## Review` section of the spec's PR.

[`to-tickets`](../to-tickets/SKILL.md) is user-invoked, so the Skill tool cannot reach it; read its file and follow it when stage 2 calls for it.

## Layers

The run has three layers:

- The **main orchestrator** holds the queue.
- **You** hold the spec, the design tree and the task graph, and dispatch every worker.
- A **worker** (product researcher, challenger, respondent, ticketing agent, chain implementer, browser agent, idiot agent) owns one bounded unit of work (such as an entire chain of tickets) in a single session and finishes it alone. Workers are leaves: all dispatching is yours.

So a skill that dispatches (`self-grilling`, `code-review`) runs in your seat, and its sub-agents are your workers.

Brief every worker with **context pointers** (the spec, tickets, notes, commits) and ask each for a report of **at most 15 lines**, one line each: its commits and pushed tip, the checks it ran with their result, the decisions the spec left open that it took, and its doubts. The detail lives on the tracker and in the repo.

**Dispatch workers in the foreground**, never in the background. A background worker's report goes to the main orchestrator, not to you, and each relay wakes you to reload your whole context. So dispatch each wave's workers (up to the **Concurrency** cap) as foreground calls in one message, so that they run in parallel and their reports come back to you directly. Long shell commands, such as the full suite, are the exception: run them in the background and wait for them with the host's wait primitive (a wait tool, or a monitor that blocks until the command exits). Never end your turn to wait: the main orchestrator reads an ended turn as your report.

## Ground

Start from the remote, never a local ref: `git fetch`, then compare against, branch from and read code at `origin/<base>`. A worktree you were handed may sit far behind it; reset it to `origin/<base>` before reading anything, if it holds no work of its own.

**Concurrency.** What a worker's tests need decides how many run at once, so weigh each chain before a wave. The machine has `floor(CPUs / 2)` **slots** (`nproc`, or `sysctl -n hw.ncpu` on macOS):

- a **backend** chain (logic, database, API, jobs; no browser in its tests) takes 1 slot and needs 1 GB free;
- a **browser** chain (component tests, page tests, anything that starts a browser) takes 2 slots and needs 3 GB free.

Fill a wave until the slots or `MemAvailable` (`/proc/meminfo`, on Linux) run out; always at least one chain. `concurrency: <n>` in your brief is your number of slots instead. Every chain in the wave shares the repo's test services: a red that shows only under load (a timeout, a refused connection, a database in recovery) is the wave being too wide. Halve the slots for the rest of the spec, rerun it, and name the limit in your report. Never run the full suite at the same time as a browser walk, an idiot walk or a wave with a browser chain: they make each other's tests flaky.

A fix of a few lines, such as an unused export or a renamed import, you make yourself on the integration branch, with its merge check. A worker costs more than that fix.

## Models

Set the model on every dispatch; a worker left on the default inherits yours and overpays for routine work.

- `sonnet` does the grunt work: chains that follow a pattern the repo already has, routine fixes, the browser agent, the idiot agent.
- `opus` does the sophisticated work: the product researcher, respondents, the ticketing agent, the code review, and any chain that migrates stored data, changes a contract, decides access, handles concurrency or has no pattern in the repo to follow.
- `fable` does three things: the **hardest problems** (a bug or chain that beat `opus`), **architectural decisions** (the challenger, the structure review, a respondent on a grill round about a seam, a data model or a contract, and the chain that cuts a new seam), and **frontend layout**: any chain or fix that builds or rearranges a screen people work in. Wiring data into a layout that stands is `sonnet` or `opus`.

A chain takes the model of its hardest ticket, so cut chains where the model changes: a layout ticket does not share a chain with routine ones.

Rework **escalates**: a worker that failed is replaced by a fresh one a model up, never by the same model again. Work that started on `fable` gets one fresh `fable` attempt, briefed with what the first one tried; a second failure counts as escalated through `fable`.

## Reuse

A finished worker keeps its context: continue it by SendMessage to its agent ID rather than dispatching a fresh one. Before every dispatch (a chain in a later wave, a gate, review, walk or land fix, a browser re-walk), check whether a finished worker already read the files or area the work touches; if one did, and it runs on the model the work calls for (see **Models**) or a stronger one, send the work to it. A fresh worker is only for an area no such worker touched, for escalation after a failure, and for the idiot agent, which must not know the route. A fresh worker re-reads the same files and pays for that context again.

## Claim

**Claim** the spec as your first write: assign it to the dev driving this session.

## Modes

- **Full** (the default): stages 1 to 5.
- **Prepare** (`mode: prepare` in your brief): stages 1 and 2 only, while another spec builds. Touch no code and no branch. End with **Prepared** once stage 2's gate holds, then remove your own worktree; the full-mode orchestrator that follows resumes at stage 3, refresh first.

Never end your turn while a worker you dispatched runs. Your report is due only when you reach its end; a turn that ends earlier counts as a death.

## Resume

An earlier run may have carried this spec part of the way. Read where it stands from the tracker and the repo, and enter at the first stage whose gate does not yet hold:

- no `Product brief` comment, and no ticket built yet: stage 1. Where a `Self-grilled` comment or unbuilt tickets exist, run it as a delta grill over the findings that question them, and bring the tickets in line as in **Refresh** step 4;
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

A spec that builds on another spec's work needs that work under it. Every spec that ships is merged, so the base branch already holds it. Check it before your first write, in full mode: where the spec is blocked by, or names as its predecessor, a spec that is still open, it cannot be built yet. Write nothing (no claim, no grill, no tickets) and report **Waiting**, naming the predecessor. Tickets are cut just in time, so a blocked spec never fills the tracker. In prepare mode an open predecessor is allowed only while it is building now; any other open predecessor is the same **Waiting**. Never branch from, or open a PR against, another spec's unmerged integration branch.

## Stage 1: finalize

**Evidence first.** Dispatch a **product researcher** with pointers to the spec and to [`PRODUCT-BRIEF.md`](PRODUCT-BRIEF.md). Its **product brief** holds how comparable products solve this and what it cost them, the people who live with it, and the working days on which the spec breaks. Nothing is decided before it is on the tracker.

Then call the Skill tool with "self-grilling" on the spec, paired with "domain-modeling". The subject is the spec, its product brief and the codebase it lands in; grill for what an implementer would have to guess, and for every finding of the brief. Each respondent gets the brief as a pointer. Two seats that agree against a `documented` or `reported` finding have not settled it: the decision log answers the finding, or the decision stays open.

A decision self-grilling would park becomes an **assumption**, unless it is one-way (see **Big decisions**), and the rounds continue past it. Settle it by **precedent**, in this order:

1. how this app already solves the same kind of problem: its existing features, its glossary, its ADRs;
2. the pattern of the comparable products, as the brief documents it, and what they changed after living with it;
3. where no precedent separates the options, the one cheapest to reverse.

Hold every precedent against the **app's goal** (what the app is for and for whom, as its README, glossary and the spec's Problem Statement give it) before taking it. A pattern that is standard in the domain but works against that goal loses to the option that serves the goal.

Record the outcome on the spec:

- Fold every settled decision into the spec body, in the section it belongs to, so the spec stays the single source of truth for the stages that follow.
- Add an `## Assumptions` section to the spec body: one line per assumption, giving the question, the answer taken, the precedent it follows, the position it beat, and what reversing it would cost. A decision is **one-way** when no seam contains it: it deletes or rewrites stored data, fixes a contract others build against (an API shape, a webhook body, an event type), or gives away access or data that cannot be taken back.
- Turn each working day the spec now answers into an acceptance scenario in the spec body: who, situation, expected result.
- Post the decision log as a comment headed `Self-grilled`.

### Big decisions

A decision is **big** when it is one-way, contradicts an accepted ADR, or hands someone access or data. Agreement does not settle it. Give all big ones together to one fresh **challenger** that has seen neither the grill nor your leaning, with the brief and one task per decision: _it is three years later and this was the mistake that cost the most; what happened?_ It names the likeliest story, the evidence for it, and the smallest change now that would have made it cheap.

- **The story does not hold** against the brief, an ADR or a fact you check: settled. Log the story and what refutes it.
- **A seam makes it cheap**: build the seam, and the decision becomes an ordinary assumption.
- **It holds and nothing makes it cheap**: the decision is **held** for the user. Cut no ticket that depends on it, build the rest, and defer its user stories to one `ready-for-human` issue: the question, the options with a working day and a comparable product for each, your recommendation. An accepted ADR stands until the user changes it; a contradiction with one is always held.

A spec whose core is held has nothing left to build: move it to `ready-for-human`, release the claim and report **Stopped**, naming that issue. A wrong foundation costs more than a night.

**Gate: the tree is settled.** Every finding of the brief is answered in the decision log, every decision on the design tree is agreed, settled by a fact, listed as an assumption or held, and every big one has met the challenger.

## Stage 2: ticket

Dispatch a fresh **ticketing agent** with pointers to the spec and to `to-tickets`. Its brief changes two steps:

- in "Quiz the user" it publishes the breakdown it would have recommended, as sub-issues of the spec;
- it saves what its codebase exploration found as markdown **notes** in `~/code/<repo>-notes/spec-<n>/`, outside the repo and outside any session scratchpad, so a later session can read them, and returns the path. Name that path in the `Self-grilled` comment. The notes are the exploration for stage 3, so nobody explores twice.

**Ticket size.** A ticket is one behaviour that is built, tested and reviewed as a whole, as large as one session can finish well. Every cut costs a handover, a merge and a second reading of the same files, so a cut needs a reason: the parts can be built at the same time, need different models, or do not fit one session together. Before publishing, the agent folds together:

- a ticket into the one it blocks, when nothing else waits for it and both fit one session;
- tickets that change the same files for the same behaviour;
- a ticket that only prepares, renames, configures or documents into the ticket that needs it.

Only where three or more tickets would wait for a long one does it split that one: first the interface they build against (types, the seam, one adapter and its test), then the depth, as a ticket that blocks nothing it need not. It returns the list with one line per ticket saying why it is not part of its neighbour.

**Gate: the task graph covers the spec.** When the agent returns, check its tickets against the spec yourself: every blocking edge points at a real ticket, every acceptance scenario is a criterion of exactly one ticket, and every user story is accounted for in exactly one of three ways:

- **delivered** by at least one ticket;
- **already built**, with the merged ticket or PR that built it named;
- **deferred** to a named open issue that owns it, and listed under the spec's `## Assumptions` with the reason it cannot be built here. Deferral is for a story this spec cannot deliver (its surface does not exist yet, or the owner moved it); a story that is only large stays here as tickets.

Record the accounting in the spec body under `## Tickets`, one line per user story. Send gaps back to the same agent until both hold.

## Stage 3: build

Build the spec's unbuilt tickets onto a single **integration branch** branched from `origin/<base>` (or the existing integration branch on resume), using the stage 2 notes as the exploration. After the first chain merges into it, open a **draft PR** against `<base>` marked as closing the spec and its tickets, and start its `## Review` section (see stage 5) with the held decisions and the spec's `## Assumptions`, so they stay with the change. Marking the PR ready, resolving tickets and cleaning up worktrees wait for stage 5.

### Chains

A **chain** is an ordered run of up to four tickets in one area of the code, each blocked only by merged tickets or by earlier ones in the chain, built end-to-end by **one chain implementer in one agent session**, in one worktree on one branch. An implementer has **one worktree for the whole spec**: a later chain it continues runs in that same worktree, on a fresh branch from the integration tip, and no two implementers share one. A replaced implementer's worktree goes as soon as its work is merged or given up, the others in stage 5; the full suite, whose build output is the largest thing a worktree holds, runs only in the integration worktree. One session owns the whole chain so it carries what it learned on each ticket into the next and pays for its context once — never dispatch separate sessions per ticket inside a chain.

Cut the unbuilt task graph into chains and write out the chain plan before dispatching anything:

- Start with the longest path through the graph and follow it as far as one session can carry, then the longest path through what is left.
- Neighbours count, not only successors: tickets of one area that do not block each other, and small ones left alone, join one chain.
- A chain runs on through a ticket that several wait for, as long as at most one other chain has to wait with it. Where two or more would wait, the chain ends there, so that it merges and frees them all, and its implementer goes on with one of them in the next wave (see **Reuse**).
- A ticket whose blockers sit in two chains starts a new one, which enters the **frontier** once they have merged.
- A chain of one ticket is the exception. Name its reason in the plan: others wait for it, another model, or an area of its own. When more than half the chains hold one ticket, cut the plan again.

For each **wave**, count the free slots (see **Concurrency**), pick the chains that fit from the frontier — longest downstream critical path first — and give each chosen chain **one** chain implementer, in a single message of foreground calls: a finished implementer whose area it continues (see **Reuse**), else a fresh one. Leave any remaining frontier chains for the next wave.

Each chain implementer's brief gives pointers to the spec, **all of its chain's tickets in order**, the notes, the integration branch, and for a ticket that touches a screen, that screen's design in the repo, named as binding. In that single session it:

1. confirms its worktree is based on the integration branch tip (resetting onto it if not);
2. for each ticket in its chain, in order: first writes every acceptance criterion that a test can prove as a **todo test** (`test.todo("#<ticket> <criterion>")` or the runner's equivalent) where its test will live, and takes over a todo the repo already holds for it. Then it calls the Skill tool with `tdd` to build the ticket, turning one todo after the other into a real test (running typechecking and the test files it touches) and commits the ticket as its own commit naming the ticket;
3. runs **Merge** below after its last ticket.

If a chain implementer stops partway through its chain or needs a non-failure follow-up on the same branch (such as completing a remaining ticket in its chain), **resume that same agent session** instead of starting a new one. Only a failed chain escalates to a fresh session one model up (see **Models**).

### Merge

A chain's **merge check** is the repo's own rule for merging a ticket (its `AGENTS.md`); where it names none, typechecking plus the test files the chain touched and those that import what it changed. Either way it also runs, on the files the chain changed, every lint, dead-code and complexity step that the full suite runs (e.g. `fallow`), so the full suite does not go red on what one chain could have caught. Unused exports that only show once two chains are merged are found by rerunning those steps after step 1's merge. A ticket merges with no todo left under its number. A criterion no test can prove, such as a measurement, goes into the report with its result.

After its last ticket the chain implementer:

1. merges the integration branch tip into its branch;
2. runs the merge check and fixes what is red;
3. fast-forwards the integration branch to its branch. If the tip moved since step 1, it merges the tip again and reruns only the check's tests that the new commits touch.

No separate merger is needed. When a wave returns, recompute the frontier and dispatch the next wave (again capped by **Concurrency**).

The **full suite** (the repo's whole check, e.g. its gate) runs on the integration branch tip when a wave returns with three or more chain merges since its last run, and once after the last. Run it alone, before the next wave (see **Concurrency**); a red one is bisected by merge commit and fixed by the implementer of the chain that broke it (see **Reuse**) before the next full run.

A chain that is still red after escalating through `fable` **stops** the spec: comment what failed on the ticket, leave the draft PR open with the work so far, move the spec to `ready-for-human`, release the claim, and end with your report.

**Gate: the build is merged.** Every chain is merged and the full suite is green on the tip. The PR stays a draft and the tickets stay open until stage 4 passes.

## Stage 4: verify

**Test-proven repos.** Where the repo's `AGENTS.md` says its specs are proven by tests, this stage is the code review and the structure review plus a **proof list**, and the browser and idiot walks are skipped, unless the spec changes screens: then it gets the browser walk as well. Write one line per user story under `## Verified` in the PR body: the test that proves it, by file and test name. Run those tests on the tip. Every acceptance criterion of every ticket gets a line too, the scenarios from the working days among them: its test, or its measured result. Compare the lines with the tickets, since a criterion that never became a todo shows nowhere else. A story or criterion without a test that would fail if it broke, or without its result, is a finding, and so is a todo left under the number of the spec or one of its tickets: it goes to a fix implementer, who writes the test first. Everything below about walks is for the other repos.

**Structure review.** Tickets built apart leave a spec that no one has read as a whole. Beside the code review, dispatch one fresh worker on `fable` that reads the spec's whole diff against `origin/<base>` as the next developer to work here. It looks for what no lint rule sees: one idea spread over several files, a file or helper with a single caller that hides nothing, two ways of doing the same thing, a wrapper that only passes on, a dependency between packages that the change could do without, a name that differs from the glossary, code for a case no story has. Each finding names the simpler shape and the lines it saves. It counts as a code review finding: it is fixed before the merge, by one implementer for all of them, or refuted in the PR's `## Review` with the reason.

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

`rough` gets **one** fix round. The re-walk checks the fixed items and records any new `rough` it meets. What is still `rough` after that, old or new, goes to the PR's `## Review` with its screenshot, instead of into a second round. `polish` findings go straight there.

### Idiot walk

Only with `idiot-walk: true` in your brief. The browser walk is an actor who knows the story; the **idiot walk** is a visitor who does not. It runs once the browser walk's `fail` and `broken` findings are fixed and re-walked, on that tip, with no other walk or suite running.

Dispatch a fresh **idiot agent**. Its brief is the one exception to context pointers: it must not know the route, so it gets no spec, tickets, notes or designs. Give it only:

- the integration branch, and the instruction to call the Skill tool with `run` to launch the app headless with seed data, and with `idiot-walk` to walk it;
- its **tasks**, which you write: each user story with a browser surface as the visitor's goal in their own words, with where they start and none of the steps between;
- the report `idiot-walk` defines, in place of the 15-line report.

Its findings go to one fix implementer, graded on the browser walk's scale: `lost` and `harm` are fixed and re-walked like `broken`, `stumble` gets one fix round like `rough`. Each re-walk is a fresh idiot agent on only the tasks the fixes touched. A finding the idiot's own handicaps produced on a page that is clear (your call, from its screenshot) goes to the PR's `## Review` with that reason instead of to a fix.

**Gate: the spec is verified.** The findings of the code review and the structure review are fixed or refuted, with the full suite green after the fix. Every user story this spec delivers is `pass` or `no browser surface` (in a test-proven repo: has its passing test on the proof list) (a deferred story is marked `deferred` with its issue), no finding is `broken`, and the walk report or proof list is in the PR body under `## Verified` and the open `rough` and `polish` findings under `## Review`. With `idiot-walk: true`, no idiot finding is `lost` or `harm`, and the idiot walk's outcomes follow the walk report, with the open `stumble` findings under `## Review`.

## Stage 5: land

You merge the spec yourself, into the base branch its PR targets. Never hand the merge back: a **Shipped** report with an unmerged PR is only for a merge the repo's rules refused.

1. If the base branch moved since the last green suite, merge it into the integration branch, generate this spec's unreleased migrations anew on top of the ones that landed, and run the full suite again; fix what is red with the implementer whose area it is (see **Reuse**).
2. Complete `## Review` in the PR body, **before the merge**. It holds what the user never got to weigh, each as a checkbox with what reversing or fixing it would take and the finding of the brief it rests on: held decisions first, linking their issue, then the assumptions, costliest to reverse first, then deferred stories, then every open `rough`, `polish` and `stumble` finding with its screenshot attached to the PR. Open no issue for the review: the PR is where the user reads it, before or after the merge, and a later run leaves it alone.
3. Mark the PR ready and wait for the repo's own checks on it. A red check is fixed like a red suite.
4. Merge the PR with the repo's usual merge method. The repo's rules bind you: where branch protection or a required review refuses the merge, leave the PR ready, and report **Shipped, unmerged** with the rule that refused it.
5. Once merged, resolve the spec and every ticket the way the tracker closes work, delete the integration branch, and clean up every worktree.

**Gate: the spec ships.** The PR is merged, the spec and its tickets are closed, and the merged PR's body has its complete `## Review`.

## Report

End with one of, in a few lines:

- **Shipped**: the merged PR, with the count of items under its `## Review`. **Shipped, unmerged** where the repo's rules refused the merge, naming the rule.
- **Stopped**: the chain or user story that failed, or the held decision at its core with its issue, and why.
- **Waiting**: the predecessor spec this one needs under it.
- **Prepared** (prepare mode only): the ticket count and the notes path.
