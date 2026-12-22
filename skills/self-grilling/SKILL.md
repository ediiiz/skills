---
name: self-grilling
description: Run a grilling session where a fresh-context sub-agent answers in the user's seat, and only the decisions that need the user get parked for them. Use when the user wants a plan grilled without sitting through it, says "self-grill", or on a wayfinder:grilling ticket the user has delegated.
---

Call the Skill tool with "grilling" and run it with one change: the user's seat is taken by a **respondent**, a fresh-context sub-agent. You stay the interviewer: the design tree, the frontier and the rounds are yours. Where the caller pairs grilling with another skill ("domain-modeling"), keep the pairing.

## A round

1. **Commit.** Compute the frontier and write down your recommended answer to every question in it, with its reason, before dispatching anything. A recommendation fixed first is one the respondent's answer cannot bend.
2. **Dispatch blind.** Start a new respondent for every round; a respondent that has seen an earlier round is no longer fresh. Its brief holds:

   - the subject: the plan, or the ticket's question plus the map's Destination and Notes, and where the material lives so it can read it itself;
   - the decisions settled so far, one line each with the reason;
   - this round's questions with their options, worded neutrally.

   **Blind** means your recommendations and leanings stay out of the brief. Ask for, per question: its answer, its reasoning, the facts it checked, and the word `human` in place of an answer when the decision hinges on something only the user knows (taste, budget, politics, a priority written nowhere).
3. **Compare** each answer with the recommendation you committed:

   - **Agreed**: both seats reached the same decision independently. Settled.
   - **Contested**: the answers differ. If one side rests on a fact you can check, check it; the side the fact supports wins and the decision is settled. If it survives as a real tradeoff, put it to the **reality test**.
   - `human`: put it to the reality test, unless it turns on money, hardware, access or a fact only the user knows. Park those.

   The **reality test** is the user's own way of deciding: _does this make sense, and do real companies operate like this?_ Walk each option through an ordinary working day at a small and at a large company, and look up how established products or companies handle it where that can be checked. Take the option that passes and log the case that decided it. **Park** the question only when several options pass or none does.
4. **Advance.** A parked decision is an unsettled prerequisite: the questions downstream of it wait, the rest of the frontier moves on to the next round.

## Finish

The session is done when every decision left on the tree is either parked or downstream of a parked one. Report:

- **Decision log**: every settled decision, one line each (question, answer, why), marking the contested ones and the fact or reality test that settled them.
- **Parked round**: the parked decisions put to the user in grilling's round format, each showing both positions: your recommendation and the respondent's answer.

When the user answers the parked round, resume rounds on whatever it unblocked.

## Grilling tickets

On a `wayfinder:grilling` ticket the user has delegated their seat to the respondent, so this skill stands in for the live exchange wayfinder asks for. Claim, record and close exactly as wayfinder prescribes, with these outcomes:

- **Nothing parked**: the decision log is the resolution comment, headed `Self-grilled`. Close the ticket.
- **Something parked**: post the decision log and the parked round as a comment, release the claim and leave the ticket open. The human's answers there finish it.
