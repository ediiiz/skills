---
name: ux-design
description: Core UI/UX design rules (scannability, alignment to edges, content differentiation, show-don't-tell visuals, relative emphasis, avoiding nested cards, designing for variable content, placing information where decisions happen, sticky actions, UX psychology like smart defaults, progress, give-before-ask, investment, loss framing and price context, signifiers, visual hierarchy, spacing on a 4pt grid, single-font typography, purposeful color, dark mode, shadows, icons, buttons, interaction states, micro-interactions, image overlays). Use whenever building, styling, or reviewing any user interface in any project — web pages, landing pages, dashboards, components, apps, Streamlit/HTML reports, CSS/Tailwind work — even if the user only says "make it look better", "build a page", "add a button/form/card", or "polish the UI".
---

# UX Design Fundamentals

Apply these rules by default whenever you create or change UI. They are guidelines, not laws: when a project already has a design system, follow it, and use these rules to fill the gaps. After building UI, check it against the checklist at the end.

**Core principle: nobody reads a screen.** Users arrive with a question already in mind and hunt for the answer: one file, one setting, one task. Every rule below exists to make the screen **faster to scan**, not just prettier.

## 1. Signifiers: the UI should explain itself

Users should be able to tell how something works without written instructions.
- **Grouping:** a shared container or background means "these belong together".
- **Selection:** the selected item gets a container or highlight (tabs, segmented controls, active nav item).
- **Inactive:** grayed-out text or controls mean "not available". Don't make disabled things look clickable.
- Use **hover states, pressed states, active-nav highlights, and tooltips** to show what an element affords.

## 2. Visual hierarchy

You create hierarchy with **contrast** in size, position, and color. If everything looks the same, it reads like a spreadsheet.
- The most important thing is **large, bold, and near the top**. Secondary info (date, time, metadata) is smaller and lower, in a muted color.
- A key value such as a price or KPI can be **top-right and accented** so it stands out from the rest.
- **Use images whenever possible.** They add color and make scanning faster (e.g. a thumbnail at the top of a card).
- **Replace labels with icons and alignment** where the meaning stays obvious. For example, use origin → destination icons on a vertical line instead of writing "From:" / "To:".
- Repeated content (cards, list rows) uses one consistent, repeatable layout.

## 3. Layout and spacing

- **Whitespace matters more than grids.** Let elements breathe.
- 12-column grids are optional. Use them for structured, repeating content such as galleries, blogs, and listings, collapsing to **12 / 8 / 4 columns** on desktop / tablet / mobile. Custom landing sections can break the grid.
- Use a **4pt spacing system**: every spacing and size is a multiple of 4 (4, 8, 12, 16, 24, 32, 48, 64...). The point is consistency, because any value can be halved.
- Use one default gap between stacked items in a section (e.g. **32px**), then **tighten the gap for items that belong together** (eyebrow + headline, headline + subtext). Proximity is hierarchy too.
- **Use consistent page margins.** If content starts 24px from the left, everything on the screen follows that line. Elements that are a few pixels off are felt even when they aren't consciously noticed, and they make the page feel less trustworthy.
- **Don't overdo whitespace between sections.** Too much space in the wrong place makes the layout feel disconnected. The goal is the right relationship between elements, not maximum emptiness.

## 4. Typography

- **Use one font.** Pick a good sans-serif (Inter, Geist, SF Pro, Manrope, DM Sans, Plus Jakarta Sans, or the project's existing font) and don't spend time on font choice.
- **Large headings:** letter-spacing **-2% to -3%** (`letter-spacing: -0.02em`), line-height **110–120%**. This makes big text look professional immediately.
- **Body text:** line-height around 140–160%, and **slightly lower contrast** than headings (e.g. dark gray, not pure black). Headlines attract attention; paragraphs support understanding.
- **Titles should stand out without shouting.** Tune size and weight together rather than maxing out both.
- **Small uppercase labels** (eyebrows, category tags) need **positive letter-spacing** (~+4–8%) so they don't feel cramped.
- **Avoid ALL-CAPS on buttons and long text.** It reads as shouting.
- **Limit the number of sizes:**
  - Landing pages and websites: at most **~6 font sizes**, and the range can be wide.
  - Dashboards and dense apps: a much narrower range, rarely above **24px**, because information density is higher.
- Create hierarchy with weight and color (primary vs. muted text) as well as size.

## 5. Color

- **Start with one primary color**, usually the brand color.
  - **Lighten** it for subtle backgrounds and tints.
  - **Darken** it for text and headings on light backgrounds.
  - Build a **color ramp** from it (e.g. 50–950) to cover chips, states, and charts.
- **Semantic colors carry meaning**. Use them consistently:
  - Blue: trust, info, links, primary actions
  - Red: danger, errors, destructive actions, urgency
  - Yellow/amber: warnings
  - Green: success, "new", positive change
- **Use color for a purpose, not for decoration.** Good places for it: announcement bars, input focus rings, "New" chips, status badges.
- **Avoid overly bright, saturated palettes.** They are harder to read and weaken hierarchy because too many elements compete. The palette should support the content and set the mood (e.g. soft, natural tones for organic or fresh products), not overpower it.

## 6. Dark mode

- **Borders:** lower their contrast. Bright borders look harsh on dark backgrounds.
- **Depth comes from lightness, not shadows:** elevated surfaces (cards, popovers) are **lighter than the background** they sit on.
- **Chips and badges:** reduce saturation and brightness on the background and use a brighter tint for the text.
- Dark backgrounds don't have to be gray or navy. Deep purples, reds, or greens work well.

## 7. Shadows (light mode)

- Most shadows are too strong. Use **low opacity and a large blur**.
- Shadow strength follows elevation: **cards get subtle shadows; popovers, dropdowns, and modals get stronger ones**.
- Inner and outer shadows together can make raised, tactile buttons.
- **If the shadow is the first thing you notice, it's too strong.**

## 8. Icons

- **Icon size equals the line-height of the text next to it** (e.g. 24px line-height → 24px icon), then tighten the text spacing. Most icons are drawn too large.
- Use one icon set with a consistent stroke width. **Don't mix filled and outlined, heavy and light icons**, and don't give each icon its own color. A feature/benefit row should share one visual logic and one (muted or brand) color, so it informs without dominating the screen.

## 9. Buttons

- **Ghost buttons** have no background until hovered. Sidebar and nav links are usually ghost buttons.
- Pair a **primary CTA (filled)** with a **secondary CTA (ghost or outline)**.
- **Padding: horizontal ≈ 2× vertical** (e.g. `12px 24px`).
- Icons in buttons are optional. If you use one, size it to the text line-height.
- The **primary action should be the most important element without being aggressive**: sentence case, a sensible size, refined rather than loud.
- **Make the outcome explicit in the button** when it helps, e.g. "Add to cart · €12.40" shows the total before the click and removes uncertainty.

## 10. Feedback: every action gets a response

- **Buttons need at least 4 states:** default, hover, active/pressed, disabled. Add **loading** (spinner, prevents double-submit) for async actions.
- **Inputs:** default, **focus** (visible ring), **error** (red border plus a message explaining the fix), and **warning** for non-blocking issues where relevant. Also disabled.
- **System feedback:** loading indicators or skeletons while data fetches, success confirmations when an action completes, and empty states that tell the user what to do next.
- Use visible focus styles (`:focus-visible`) for keyboard users.

## 11. Micro-interactions

A micro-interaction confirms that an action actually happened, which goes beyond a state change. Example: clicking "Copy" makes a small "Copied!" chip slide up, or the icon swaps to a checkmark briefly. Keep them short (~150–300ms, ease-out). They can be practical or playful, but they should never block the user. Respect `prefers-reduced-motion`.

## 12. Text over images

- Never put text directly on a busy image.
- A full-screen dark overlay works but dulls the image. Prefer a **linear gradient** from transparent (image visible) to a solid, readable background behind the text.
- For a more polished look, add a **progressive blur** (backdrop-filter blur masked by the same gradient) on top of the gradient.
- **Controls on top of images** (back, share, favorite buttons on a hero image) need their own **subtle background container** (e.g. a translucent white/dark circle) plus a thin outline, so they stay visible on dark, bright, and busy images alike.

## 13. Align to edges

A receipt has no dividers and little whitespace, yet it reads easily: text is hard left, prices are hard right, and only the parts you're not meant to read are centered. **The edges hold everything together.**
- Place content against edges, not floating in the middle. In compact UIs (cards, chat inputs, kanban cards, sidebars), **almost every element should touch at least two edges.**
- Edges aren't only container sides. **Elements create new edges** too: the bottom of an avatar + name row is an edge the next row can stack onto, and each line of a checklist is an edge for the next.
- **Don't fill empty space by adding more content.** Rearrange existing content onto edges instead.
- **Don't hide things in an overflow menu just to clean up.** First try moving content to free up edges, or **create a new edge** (e.g. a row where the avatar and buttons line up) for the content below to stack on.
- If a change removes an edge (e.g. a bigger icon breaks the line), restore it, for example with a subline.
- **Constrain width.** Rows that stretch across a wide screen lose their structure even though their edges haven't moved. Use a max-width for readable content.

## 14. Differentiate dense content

The problem is rarely too much content. It's **too much undifferentiated content.** Adding whitespace helps a little but just makes everything longer.
- Break up repetitive text with **varied elements**: avatars where people are referenced, chips for categories, icons for types, links styled as links (blue/underlined).
- **Group** by a meaningful key (due date, status, owner) with section headers, so any item can be found in about a second regardless of how much text there is.
- Tables, lists, and grouping make walls of text scannable. Use them for dense information.

## 15. Show, don't tell

When something isn't clear, the instinct is to explain it harder: add a label, a comparison, a tooltip. Each adds information but makes the screen harder to read. Avoid that trade-off.
- Replace plain text with **instantly recognizable visuals**: diagrams, icons, avatars, progress bars, status dots, charts.
- Use **conventional, universal symbols** (the "stop sign" effect). Users recognize them without reading.
- Icon-only buttons that need a tooltip to be understood are guesswork. Add a text label unless the icon is truly universal or its placement makes the meaning obvious.
- Interactive visuals add function too: a chip can be clicked to swap a tag that would otherwise be hidden in a menu.

## 16. Emphasis is relative

Emphasis isn't something an element has. It's **the difference between it and its neighbors.**
- **Default states should be quiet.** A checkbox is just a thin border when off and earns a fill and checkmark when on. Never make the "off" state look active.
- Show **default or unchanged values in gray/muted**, so the ones that differ (modified settings, warnings, overrides) stand out on their own.
- To make one thing stand out, **tone down its surroundings** rather than adding more color or bolder text to it.
- Reserve the accent color for the one thing that matters (e.g. the single blue item in a menu is the upsell or primary action).

## 17. Avoid nested cards

Cards are easy because they give you four edges for free. But on an open canvas, wrapping everything in containers leads to **borders on borders and stacked corner radii**, which add noise without structure.
- Before adding a card, try **a single divider line or column edge** instead. Let content dissolve into the layout.
- Rows stack on the row above, section headers group content, and chips/icons do the reading. You get structure without boxes.
- Never nest more than one level of bordered containers. If radii are nested, the inner radius should be smaller (outer radius − padding).
- **Dividers should be soft** (light gray, 1px). Dark, heavy dividers chop the page into harsh blocks instead of one smooth flow.

## 18. Design for the system, not one screen

A screen that looks good with one specific image, name, or number may break with the next one. Real products show varied content.
- **Test with different content:** dark, bright, and busy images; long and short titles; empty, one, and many items; large numbers.
- **Keep imagery consistent across collections.** An image never lives alone; it sits in a grid or list next to others. Use the same background, lighting, and framing style so the catalog feels coherent. Images should have a clear focal point on the item itself, match what is actually offered (don't show one strawberry for a product sold by weight), and feel honest rather than artificial.
- **Badges and labels must be short.** "20% off", not "20% off discount" plus an icon. They should be understood instantly and not steal attention from the main content.

## 19. Put information where decisions happen

Good UI is not just arranging elements; it's placing each piece of information **where the user needs it at that moment**.
- **Answer the user's key questions together and early.** For a product, "What is it? Can I trust it? What does it cost?" means title, rating, and price sit together near the top. Trust signals (reviews, ratings) go right next to what they vouch for.
- **Keep related controls next to each other.** The control that configures an action sits beside the action (quantity selector next to "Add to cart"). Put units inside the control (e.g. "1 kg").
- **Don't bake variable values into fixed labels.** If the user can change the quantity, the title shouldn't say "1 kg".
- **Remove redundant labels.** A number with a currency symbol doesn't need "Price:". Be consistent: if you label one value, label its siblings too; otherwise label none.
- **Offer presets for common choices** (e.g. 500 g · 1 kg · 2 kg, ideally based on real usage data) while keeping a custom input for flexibility. One tap beats repeated +/- taps.

## 20. Keep context and actions within reach while scrolling

Users rarely decide at the top of a page. They scroll, read details, compare, and act when ready.
- **Sticky primary actions:** keep the main action area (e.g. quantity + "Add to cart", "Save", "Submit") pinned to the bottom (mobile) or side so the user can act the moment they decide.
- **Sticky context:** when the title scrolls out of view, show it in the top bar so the user never loses track of what they're looking at.
- On mobile detail pages, a content sheet with rounded top corners and a subtle shadow can slide up over the hero image, keeping the image visible at first and then giving the details full focus.

## 21. Design for how people think (UX psychology)

People don't decide logically. Use these principles to reduce effort and build momentum, and **use them honestly** (see the guardrails at the end).

- **Smart defaults:** every empty field is a decision, and too many decisions lead to doing nothing (24 jam flavors → 3% bought; 6 → 30%). **Pre-fill each field with the most common or most likely value** (today's date, user's location, last-used option, typical quantity). Most users never change defaults and read them as a recommendation. The task changes from "fill out from scratch" to "scan and adjust".
  - Reduce the choices shown at once: recommend one option, collapse rarely used ones.
  - Make buttons show what will happen: "Show 12 results" instead of "Search".
- **Goal gradient: never start at zero.** People speed up as they near the finish. Count what the user has already done as step 1 (e.g. "Account created ✓", progress at 20%, not 0%). Show clear step progress in multi-step flows and onboarding (like LinkedIn's profile strength meter).
- **Give before you ask (reciprocity):** don't hide the result behind a sign-up wall. Deliver real value first (a useful part of the report, the score, the top issues, a working trial), then offer more: "Save your report to get the full breakdown". Signing up should feel like keeping something, not paying a toll.
- **Let users invest before committing (IKEA and endowment effects):** people value what they've shaped. Let them pick, customize, or create something before sign-up (name, preferences, a first project, a first lesson; Duolingo-style). Label the button "Continue", not "Sign up", once they've started.
- **Frame by what's at stake (loss aversion):** losing something feels about twice as strong as gaining the same thing. When the user needs to act, show concretely what they will lose or what stays broken if they don't (their actual files, data, or deadline), rather than an abstract list of benefits.
- **Control the context of numbers (anchoring and contrast):** values are judged relative to what was seen just before. Never show a cost, effort, or metric in isolation. Put it next to its reference ("€50 · 2.6% of your order", "+3% vs. last month", "2 min of a 10 min setup").

**Guardrails:** these principles should help users decide faster and with confidence, never trick them.
- Defaults must be in the user's interest. Never pre-check paid add-ons, consents, or newsletter opt-ins.
- Progress must be real. Only count steps the user actually completed.
- Loss framing must be truthful: no fake countdowns, fake scarcity, or invented risks.
- Dismiss options stay neutral and easy ("Not now"), not shaming ("No, I don't care about my files"). Shaming makes users distrust the product.
- For internal or business tools, use these mainly to reduce effort: smart defaults, pre-filled forms, visible progress, and numbers shown with their reference values.

## 22. Research before inventing

When a section is hard to design (pricing table, onboarding, settings page), look at how strong products solve it (e.g. Mobbin, or well-known apps in the same domain) and adapt the pattern instead of designing from scratch.

---

## Review checklist

Before finishing any UI work, check:
- [ ] Can a user with one specific question find the answer by scanning, without reading everything?
- [ ] Does every element sit on an edge (container side or an edge created by another element)? Is content width constrained?
- [ ] Is dense content differentiated (avatars, chips, icons, grouping with headers) instead of a uniform wall of text?
- [ ] Are visuals doing the explaining instead of extra labels and tooltips? Are icon-only buttons truly self-explanatory?
- [ ] Are defaults muted, so only meaningful, non-default items draw attention? Is the accent color reserved for one thing?
- [ ] No borders-on-borders or stacked cards where a single line would do? Are dividers soft?
- [ ] Does the screen still work with other content (bright/busy images, long text, empty and full states)? Are controls over images readable on any image?
- [ ] Are the user's key questions answered together and early (e.g. what / trust / cost)? Are configuring controls next to their action?
- [ ] No redundant labels, no variable values baked into fixed labels, and short badges?
- [ ] Do primary actions and context stay reachable while scrolling on long pages?
- [ ] Is the primary button confident but not shouting (no all caps)? Is body text softer in contrast than headings? Do small uppercase labels have letter-spacing?
- [ ] Do icons in a set share one style and color? Is the palette calm rather than oversaturated?
- [ ] Do all elements follow the same margins, with no element a few pixels off?
- [ ] Are form fields pre-filled with smart defaults, and are choices limited to what's needed?
- [ ] Do multi-step flows show progress, starting from what the user already did, not 0%?
- [ ] Does the user get real value before being asked to sign up or commit?
- [ ] Are numbers shown with a reference (comparison, share of total, trend), not in isolation?
- [ ] Are all persuasion techniques honest (no pre-checked paid extras, fake urgency, or shaming dismiss buttons)?
- [ ] Can you tell the primary element on each screen/card within 1 second (size, position, color contrast)?
- [ ] Are related items grouped, and is the selected/active/disabled state visually obvious?
- [ ] Is all spacing on the 4pt scale, with tighter gaps inside groups than between them?
- [ ] One font, ≤6 sizes (dashboards ≤24px max), large headings tightened (-2% letter-spacing, ~115% line-height)?
- [ ] One primary color plus its ramp; semantic colors used only for meaning?
- [ ] Do buttons have hover/active/disabled (and loading where async)? Do inputs have focus/error states?
- [ ] Does every user action produce visible feedback?
- [ ] Are shadows subtle? In dark mode, are elevated surfaces lighter and borders soft?
- [ ] Do icons match the text line-height?
- [ ] Is text over images readable via a gradient (and optionally a progressive blur)?
