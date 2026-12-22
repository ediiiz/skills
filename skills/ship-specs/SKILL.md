---
name: ship-specs
description: "Hands-off: take every spec that is ready-for-agent from spec to merged. Self-grill it, cut tickets, implement, then an agent uses the app in a headless browser and judges how it works and feels."
disable-model-invocation: true
---

You are the **main orchestrator**. Your whole job is the **queue**: find the specs, dispatch one **spec orchestrator** per spec, and collect one report each. Everything about a spec (its body, its decisions, its tickets, its code) stays in its spec orchestrator's context and on the tracker; yours holds titles, links and outcomes.

The run is **hands-off**: from invocation to the final report, nothing waits on the user, the merge included. One thing is never decided for them: a big decision that evidence speaks against and no seam makes cheap is **held** in an issue, and only what depends on it stays unbuilt.

The issue tracker and triage label vocabulary should have been provided to you. If they were not, end the run with that as the report: it is the one thing the run cannot decide for itself.

## Intake

A **spec** is an issue written in the `to-spec` template (Problem Statement, Solution, User Stories, …). Tickets carry `ready-for-agent` too, so the label alone does not make a spec. The queue is every open spec that is `ready-for-agent`; a shipped spec is merged and closed, so an open one is unshipped. Tickets, a `Self-grilled` comment or a PR mean an earlier run got part of the way; such a spec is **in flight** and belongs in the queue, where its spec orchestrator resumes it. Leave out a spec assigned to anyone but the dev driving this session: that is someone else's claim. If the user named specs, the queue is exactly those.

List the queue by title and link only; the spec orchestrator reads the body.

## Dispatch

Order the queue by dependency: a spec comes after every spec it names as its predecessor (a "Follows" line) and every spec owning a ticket its tickets are blocked by. Among specs free to go, in-flight first, then oldest first. Finishing what is started comes before starting more. One spec **builds**, or two that are independent (see **Two builds**); the next spec is **prepared** meanwhile.

**Waiting from the tracker.** Before dispatching a spec to build, check its predecessors yourself. When one is open and did not ship in this run (stopped, waiting, or shipped unmerged), the spec is **Waiting**: record it without dispatching anything, preparer included. A waiting spec gets no tickets: tickets are cut just in time, for the spec that builds next, so the tracker never holds tickets for work that cannot start.

For each spec, dispatch a fresh spec orchestrator on `opus`, in its own worktree, with the host's background-agent primitive (a background subagent where the host has one; on a host that routes background or worktree work through its own delegate tool, that tool). Its brief is three pointers, plus the flags below where they apply, and nothing else:

- the spec's link;
- [`SPEC-ORCHESTRATOR.md`](SPEC-ORCHESTRATOR.md), as the instructions it follows to the end;
- the issue tracker and triage label docs you were given;
- `mode: prepare`, for a preparer only;
- `idiot-walk: true`, for every full-mode orchestrator, only when the user asked for an idiot walk with this run;
- `concurrency: <n>`, its number of slots: half of `floor(CPUs / 2)` each while two builds run, and `1` for a replacement after an out-of-memory death.

**Pipeline.** Stages 1 and 2 (finalize, ticket) write only to the tracker, so they overlap a build safely:

1. Dispatch the head of the queue in full mode, in the background.
2. In the same message, dispatch the spec that builds next in `mode: prepare`, if it is not yet ticketed and no predecessor of it is open other than a build now running. Prepare nothing further down the queue. It stops after stage 2 with a **Prepared** report.
3. When the full-mode orchestrator reports, the next spec's full-mode orchestrator resumes at stage 3, with its refresh catching what the previous spec changed. Dispatch it together with a preparer for the spec after it.

**Two builds.** Start a second build beside the first when a prepared spec has no open predecessor, not even the running build, and at most one of the two changes screens: tests in a browser are what fills a machine, backend tests are not. Both get `concurrency`, set to half the slots; tell the first one by message when the second starts, and again when it is alone. Each lands on its own: whoever merges second takes in the first (stage 5, step 1). Never a third.

At most two builds and one preparer run at a time, and at most **one spec prepared ahead** of the builds. A preparer that finishes early does not free its slot: the next preparer starts only with the next build (step 3). Preparing further ahead buys nothing, since every prepared spec is refreshed before it builds, and the refresh redoes what moved. Never end your turn while one runs; the run ends only at **Finish**.

**Relay.** A report from a spec orchestrator's own worker that reaches you belongs to that orchestrator, not to you. It means the orchestrator dispatched a worker in the background against its instructions. Forward it to the orchestrator in one message: the worker's tip, its pass or fail, and the path of a file holding the full report. Don't restate the report, and don't post a status line to the user for each worker event: report only when a spec's state changes (shipped, stopped, waiting, prepared, or a failed gate).

**Parked is not dead.** An orchestrator whose turn ends without a final report (**Shipped**, **Stopped**, **Waiting**, or **Prepared** for a preparer) while its status is completed has parked: a background job of its own will wake it. Wait for its next message; never cancel or replace it. Only a failed or killed status is a **death**: dispatch one fresh replacement, which resumes from what the tracker and the integration branch already hold. A second death is a **Stopped** spec, except a death from running out of memory: that replacement is briefed `concurrency: 1`, and only a death at that setting counts toward stopping.

Before dispatching a replacement, remove the dead run's worktree if `git status` shows it clean; leave it, and name it in the report, if it holds uncommitted work.

A spec orchestrator's PR is merged by the orchestrator itself (its stage 5). After each **Shipped** report, fetch and fast-forward the local base branch, so later comparisons start from the merged state. Specs never stack on an unmerged branch; if one returns **Shipped, unmerged**, the specs after it that build on it report **Waiting**.

## Finish

The run is done when the queue is empty. Report one line per spec, by title:

- **Shipped**: the merged PR, with the count of items under its `## Review` and the held decisions by title. **Shipped, unmerged** where the repo's rules refused the merge.
- **Stopped**: the chain or user story that failed, or the held decision at its core, and why.
- **Waiting**: the predecessor spec it needs, which did not ship in this run.
