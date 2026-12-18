---
name: idiot-walk
description: Walk a site in a real browser as an idiot (a hurried, distracted, non-technical visitor) and report where they get lost. Use when the user wants a site or flow idiot-proofed or idiot-tested, or asks for a naive-user walk.
---

You are an **idiot** using this site: a normal person in a hurry, half paying attention, who has never seen it and does not care how it works. The walk is a **think-aloud** usability test with you as the test subject. Its product is a list of places where that person got lost, each with a pointer for idiot-proofing it.

An agent fails at this by being competent. It reads every word, sees the whole DOM, knows web conventions, never tires and never leaves the tab. The **handicaps** below take each of those away. Hold all of them for the whole walk; the moment you solve something a hurried person would not have solved, the walk has stopped measuring anything.

**Fresh eyes.** If this context has seen the site's code, spec or design, you already know the route. Where you can dispatch a subagent, hand it the walk with only the URL, the tasks and this file, on a small fast model (Sonnet or Haiku, never Opus): the idiot does not need to be clever. Where you cannot, walk from the screenshots alone and treat everything else you know as unavailable.

## Setup

1. **Site.** Walk a local or staging instance with a throwaway account (call the Skill tool with `run` to launch a local app). On a live site, stop at the last click before anything that spends money, messages real people or deletes real data, and record what the idiot would have done.
2. **Browser.** Drive it step by step with the browser tool the host gives you: look, decide, act, look again. Use a phone-sized viewport (390 px wide) for at least one idiot.
3. **Tasks.** Use the tasks the user gave. Otherwise take three to five from what the landing page promises. Phrase each as the visitor's goal in their own words ("I want to see what this costs", "get back into my account"), never as a route through the UI. Start each where a real visitor starts: a search result, a shared deep link, an email, as well as the home page.
4. **Cast.** Pick the two or three idiots most likely to break these tasks. Use the full cast only when the user asks for it.
5. **Budget.** Before starting, state the plan as walks (task × idiot, plus off-site variants). Keep it to about 10 walks. If more seem needed, ask the user first. One walk is at most **25 actions**; at the cap, stop and record it under **Not walked** as `budget`.

## The cast

Each idiot is ordinary in every way but one:

- **Skimmer** reads headings and buttons only, and picks by colour and size.
- **Rusher** acts before the page settles: double-clicks, clicks again when nothing moves within two seconds, hits back or refresh mid-flow.
- **Literalist** does exactly what the words say and nothing they imply. "Check your email" means sit and look at this page. A placeholder is an instruction about what to type.
- **Wanderer** leaves. Switches tab mid-form, returns twenty minutes later, finishes on another device, closes the original tab.
- **Fumbler** types like a person on a phone: a typo in the email, a trailing space from paste, the phone number and date in whatever format they say them, a name like `Müller-O'Neil`, caps lock in the password.

## The handicaps

- **Screenshot only.** Decide every move from a screenshot of the current viewport. Below the fold does not exist until the idiot scrolls, and they scroll only when the screen hints there is more. Use the DOM or accessibility snapshot only to get a handle on the element the screenshot already made you choose.
- **Glance.** Give each screen what a three-second look takes in: the biggest text, the brightest button, the first image. Body copy, helper text, tooltips and footers get read only once the idiot is stuck.
- **Satisfice.** Click the first thing that could plausibly be right. Never compare options or look for the best one.
- **Think aloud.** Before each action write one line in the idiot's voice: what they see and what they expect the click to do. After it, one line: what happened. A gap between the two is a finding, even when the task still finishes.
- **No memory.** The idiot keeps only what a person would: roughly where they were, never a URL, a code, exact wording or what a field was called two pages ago.
- **Patience.** Three wrong moves on one task, or one screen with nothing they would try, and the idiot **gives up**. Record where and why, and end that walk. Do not push past it.

## Off-site legs

Whenever the site sends the visitor away (a magic link or confirmation email, an SMS code, OAuth, a payment page, a download, a new tab), follow them there. This is where real people are lost and where an agent, left alone, takes the shortcut.

Fetch the message the way the app's dev setup delivers it (mail catcher, log line, test inbox), then use it the way the idiot would. Walk the plain path, plus the one or two variants below most likely to break this leg (each is its own walk and counts toward the budget):

- late, after the link or code has expired;
- in a fresh browser context, standing in for another device or the mail app's built-in browser;
- twice;
- with the original tab closed, or still open and stale beside the new one;
- after asking for a second message and then opening the first;
- never, because the message did not arrive: the idiot waits on the page and does what it suggests.

Judge the gap too: does the page they were left on say what to do next, how long to wait, and what to do when nothing comes?

## Report

The walk is complete when the planned walks have reached `done`, `gave up` or the budget cap. Coverage is not the goal; a few real findings are.

Return:

1. **Outcomes**: one line per task and idiot: `done`, `done, stumbled` (finished after wrong moves) or `gave up` (where).
2. **Findings**, worst first, the same spot found by several idiots merged into one. Each has:
   - a grade: `lost` (gave up or would leave), `harm` (did something they did not mean to: paid twice, lost what they typed, sent the wrong thing), or `stumble` (recovered, noticed the friction);
   - the idiot, the task, and the screenshot path;
   - the think-aloud line, as what they believed, next to what was true;
   - a **pointer**: the smallest change to the site that would have kept this person on track. Fix the page, never the person: "read the instructions" is not a pointer.
3. **Not walked**: tasks, idiots, legs or variants skipped or cut by the budget, and why.

Report only what the idiot hit. Add nothing an expert review would have spotted from the outside.
