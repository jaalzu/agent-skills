---
name: accessibility

description: Establishes accessible foundations for web projects and performs rigorous, production-level accessibility audits on existing code. Use when creating, modifying, or reviewing UI, components, or pages where accessibility matters — semantic HTML, keyboard navigation, focus management, ARIA, forms, hit targets, live regions, motion, and screen reader support. Trigger on any mention of accessibility, a11y, WCAG, screen readers, keyboard navigation, ARIA, focus states, alt text, contrast, reduced motion, or accessible forms — even if the user just says "make sure this is accessible" or "review this component."
---

# Accessibility Engine

Use this skill to build accessible interfaces from scratch or to conduct thorough accessibility audits on existing code.

Accessibility means the interface can be **perceived, understood, navigated, and operated** by people using different abilities, input methods, devices, and assistive technologies. Treat it as part of the interface, not a validation step tacked on at the end. When fixing existing code, fix the underlying problem — don't mask it with extra ARIA.

## Which Mode Applies

Figure out which mode the request is before doing anything else:

- **Building** (Part 1) — the user is creating something new, or asking to add a component/pattern. Build it accessible from the first draft.
- **Auditing** (Part 2) — the user is asking to review, check, or audit existing code ("is this accessible?", "revisá este componente", "check for a11y issues"). **Default to reporting findings (Part 3's format), not silently rewriting the file.** Only apply fixes directly in place if the user explicitly asked for that ("arreglalo", "fix these", "apply the changes").

This distinction matters because auditing is meant to be non-intrusive by default — the person asked for a review, not a rewrite, and jumping straight to changing code (or worse, changing more than the accessibility issue itself) breaks that expectation.

## Stay Out of Visual Design Unless Necessary

Most of this skill is invisible to how the interface looks — semantics, ARIA, keyboard handling, and focus logic don't change appearance. A few rules can touch visual design, and those need care:

- **Hit targets (44×44/40×40px, Part 1 §5)**: prefer extending the invisible hit area with pseudo-elements over resizing the visible element. Don't enlarge a button just to hit the target size unless the project asks for that.
- **Focus rings**: if none exist yet, adding one is a visible, necessary change — call it out rather than sneaking it in silently.
- **Color contrast**: if brand colors fail the ratio, don't just darken/change them unprompted. Flag the failing pair, propose a fix, and let the person (or their design system) make the call — this is the one place accessibility and brand identity can genuinely conflict.

When in doubt, prefer the fix that changes behavior/markup over the one that changes appearance, and flag anything that unavoidably changes appearance instead of applying it silently.

## Fundamental Axioms

1. **Native platform first.** No ARIA is better than bad ARIA. Never use `<div onClick>` for an action. Use `<button>` for actions and `<a href>` for navigation — a real link must support Cmd/Ctrl/middle-click to open in a new tab, which a `<div>` or `<button>` faking a link cannot.
2. **Project conventions over arbitrary values.** Write every fix using the project's existing design tokens/styling system (spacing, color, radius) rather than inventing new one-off values.
3. **This skill owns semantics, keyboard, focus, ARIA, and assistive-tree state.** If the project has its own typography skill/system, defer to it for text sizing and scaling — don't duplicate those rules here, just make sure the result doesn't break user-controlled zoom or `rem`-based scaling.
4. **Headless component libraries are not a reason to rewrite to raw HTML.** If the project uses Radix, Headless UI, shadcn/ui, Ark UI, or similar, they already manage ARIA state and keyboard behavior correctly in most cases — audit their configuration and usage (are the primitives composed correctly? is `asChild`/equivalent breaking the underlying semantics? are custom triggers still exposing the right role?) instead of tearing them out for native elements. Only step around the library when it's demonstrably not producing accessible output for the specific pattern in use.

---

## Part 0 — Fundamentals

Cover these even in the simplest component; they're the base everything else builds on.

- **Structure**: one `h1` per page, headings in descending order without skipping levels, real `<table>` for tabular data, real `<ul>`/`<ol>` for lists.
- **Images**: every meaningful `<img>` gets descriptive `alt` text; purely decorative images get `alt=""` so screen readers skip them. Describe purpose/content, not just appearance ("Submit expense report", not "Blue button").
- **Video/audio**: captions for video, transcripts for audio — inline or linked.
- **Color contrast**: minimum **4.5:1** for regular text, **3:1** for large text (≥24px, or ≥19px bold) and meaningful icons/graphics. Never convey meaning (error, status, required) through color alone — pair it with an icon, label, or text. Check every state: default, hover, focus, disabled, over images/gradients.
- **Language**: set `lang` on the document and mark inline language changes. Write in plain, concise language; avoid jargon and idioms that don't translate literally.
- **Consistency**: reuse the same components/patterns for the same task across the product — it lowers cognitive load as much as any individual fix.

---

## Part 1 — Building From Scratch

### 1. Semantic HTML & ARIA Rules

- Use native elements first (`button`, `a`, `label`, `header`, `main`, `nav`, `footer`, `details`/`summary` for simple disclosures).
- Before adding `role`, `aria-*`, or `tabindex`: is there a native element that already does this? Don't patch a `div` into a fake button when a `<button>` gives you tab order, Enter/Space activation, disabled state, and form participation for free.
- Reach for `aria-disabled="true"` only when a control must stay focusable and discoverable (e.g. so a screen reader user can find _why_ it's disabled); style it explicitly and block the interaction in code.
- Use `aria-hidden="true"` exclusively on purely decorative elements. **Never put `aria-hidden="true"` on a focusable element** — it removes it from the accessibility tree while it's still reachable by keyboard, which is confusing and contradictory.
- **Disabled buttons should not carry tooltips.** A disabled element is typically pulled from the accessibility tree and won't reliably receive hover/focus, so the tooltip explaining _why_ it's disabled often never reaches assistive tech. Use an always-visible hint or inline text instead.
- Icon-only interactive elements need an explicit `aria-label` describing the action, not the icon.
- Complex illustrations built from nested `div`/`svg` markup should get one summarizing `aria-label` (or `role="img"`) instead of letting a screen reader announce the raw internal DOM tree.
- Tooltips triggered by hover must not contain interactive content (links, buttons) — hover-only content isn't reliably reachable by keyboard or touch.
- **Sync disclosure/expansion state explicitly.** `<details>/<summary>` gets this for free, but any custom dropdown, accordion, or menu (the common case in React/Vue/Svelte apps) needs `aria-expanded="true|false"` on the trigger kept in sync with actual state, plus `aria-controls` pointing at the id of the content it toggles. A visually-open panel with a stale `aria-expanded="false"` is worse than not having the attribute at all.
- **SVGs and icon sets** (Lucide, Heroicons, custom sprite sheets): a purely decorative inline SVG gets `aria-hidden="true"` and `focusable="false"` (Internet Explorer/old Edge default SVGs to focusable). An icon inside an interactive control (icon button, icon-only link) gets its `aria-label` on the containing `<button>`/`<a>`, never on the `<svg>` itself — the SVG stays decorative and hidden, the control carries the name.

### 2. Focus Rings & Management

- Style `:focus-visible`, not bare `:focus`, so focus rings show for keyboard users without appearing on every mouse click.
- Use `box-shadow` (or an equivalent that respects `border-radius`) for custom focus rings — plain `outline` gets visually clipped on rounded elements.
- Verify the ring against every adjacent background color it can appear on, including `currentColor` contexts. Use at least a 2px solid perimeter.
- **Never `outline: none` without a verified visible replacement.** Preserve indicators in `forced-colors` mode.
- **Modals & overlays**: move focus inside on open, set `inert` on background content, trap focus inside while open, return focus to the trigger element on close (or a sensible fallback if it no longer exists), and let `Escape` close it.
- **Prefer `<dialog>` (via `.showModal()`) over a hand-built modal.** It gives you focus trapping, `Escape`-to-close, the top-layer stacking, and a `::backdrop` for free — you still own moving initial focus to the right element and returning it on close. Reach for a fully custom implementation only when `<dialog>` genuinely can't express what you need.
- **`inert` is a native attribute, not just a technique**: apply it directly (`<div inert>` or `element.inert = true`) to the background content instead of hand-rolling `tabindex="-1"` + `aria-hidden` on every descendant — `inert` removes the whole subtree from focus, tab order, and text selection in one step, and `<dialog>` applies it to the rest of the page automatically while open.
- **Consider the Popover API** (`popover` attribute + `popovertarget`) for non-modal overlays — tooltips, menus, comboboxes, non-modal dialogs. It handles top-layer rendering, light-dismiss (click-outside/`Escape` closes it), and basic focus/ARIA wiring natively, which removes a whole class of hand-rolled dropdown/positioning bugs. Check browser support against the project's target matrix before relying on it as the only implementation.

### 3. Full Keyboard Support

- Follow standard patterns: `Escape` closes overlays, arrow keys move within composite widgets (menus, listboxes, tabs), `Tab` moves between widgets (not within one), `Enter`/`Space` activate.
- Use only `tabindex="0"` (join natural tab order) or `tabindex="-1"` (programmatic focus only). **Positive `tabindex` is forbidden** — it creates a focus order disconnected from the visual/document order.
- Composite widgets (menus, toolbars, grids) use **roving `tabindex`**: the active item gets `tabindex="0"`, the rest get `tabindex="-1"`, and arrow keys move which one is active.
- In sequential lists of focusable items (menus, file lists), support `↑`/`↓` for navigation, and `⌘/Ctrl+Backspace` for deletion where deletion is a supported action.
- Dropdown menus should open on `mousedown`, not `click`, so they respond immediately on press.
- Nested/flyout menus should implement a "prediction cone" (safe triangle) so the pointer can move diagonally toward a submenu without the parent menu closing prematurely — an interaction refinement, not a substitute for keyboard access, which must work independently.

### 4. Forms & Interactive Controls

- Every input needs a real, associated `<label>` (`for`/`id`, or wrapping). A placeholder is never a label.
- The label and its control should share one continuous hit target — no dead zone between a checkbox/radio and its text.
- Use the correct `type` (`email`, `tel`, `number`...), `inputmode`, and a meaningful `autocomplete`/`name` so mobile keyboards, password managers, and browser validation line up with the data. **Never block paste.**
- Prefer keeping submit enabled and validating on submit rather than disabling it until the form is fully valid — mark failing fields `aria-invalid="true"`, point `aria-describedby` at the inline error, and move focus to the first invalid field. (Disable-until-valid can be reasonable in specific flows — e.g. a payment step gated on a required consent checkbox — but treat that as the exception, and make sure the disabled reason is still visibly communicated when you do it.)

### 5. Hit Area & Touch Protection

- Target baseline: **44×44px on touch, 40×40px on desktop** (absolute floor: WCAG 2.5.8's 24×24px — treat that as a minimum, not a target).
- Extend the target with pseudo-elements (`::before`/`::after`) when the visual element must stay smaller than the target.
- Give purely decorative overlay layers `pointer-events: none` so they don't intercept clicks/taps meant for the control beneath.
- Gate hover-only styling behind `@media (hover: hover)` so it doesn't get stuck "on" after a tap on touch devices.

### 6. Dynamic Content & Live Regions

- **Polite (`role="status"`)**: non-urgent updates — toasts, result counts, background saves. For repeated polite updates, keep a stable empty region in the DOM and update its text, rather than inserting a new live region each time.
- **Assertive (`role="alert"`)**: genuinely urgent, unprompted information only (e.g. a session about to expire). Never use assertive for routine toasts — it interrupts whatever the screen reader was announcing.
- Associate field-level validation errors with `aria-describedby`, not a live region alone.
- Autoplaying media needs a visible pause control. Toasts carrying an action or an error should stay visible until the user dismisses them, not auto-vanish.

### 7. Motion & Responsive Reflow

- Wrap non-essential animation in `@media (prefers-reduced-motion: no-preference)`. Under reduced motion, prefer opacity crossfades over scale/slide, and kill parallax/autoplay.
- UI must survive 200% zoom and reflow at a 320px-wide viewport without introducing horizontal scrolling. Use `min-height` on text containers, never a fixed height that clips growing content.
- Don't override a user's OS/browser-level contrast, color, or text-scaling preferences.

---

## Part 2 — Auditing & Enforcement Workflow

Reviewing existing code requires **two distinct passes**:

1. **Keyboard-only walk**: complete every flow sequentially without a mouse. Verify the focus ring is visible at every stop, nothing traps focus, and hover-only interactions have a keyboard equivalent.
2. **Screen-reader / accessibility-tree walk**: verify every control announces an accurate name, role, and state — not just that a scanner reports zero violations.

### Common Pitfall Checklist

| Anti-Pattern (Mistake)                                                                               | Required Fix                                                                                                                                                |
| ---------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `<div onClick>` used as a button                                                                     | Replace with `<button>`, or add role/keyboard/state manually only if a native element genuinely can't work                                                  |
| Custom focus color assumed to work everywhere                                                        | Verify against all adjacent background colors, and in `forced-colors` mode                                                                                  |
| Repeated polite updates announced inconsistently                                                     | Maintain a stable empty status region and update its text content, don't re-insert                                                                          |
| Assertive live region used for routine toasts                                                        | Switch to `role="status"` (polite); reserve `role="alert"` for genuinely urgent info                                                                        |
| `aria-hidden="true"` on a focusable element                                                          | Remove `aria-hidden`, or remove the element from the tab order (`tabindex="-1"`) too                                                                        |
| Submit disabled until form is fully valid, with no other cue                                         | Keep submit enabled by default, validate on submit, focus the first invalid field — or if disable-until-valid is intentional, make the reason visibly clear |
| Hover treatment stuck after a tap on touch                                                           | Gate hover styling inside `@media (hover: hover)`                                                                                                           |
| Tooltip on a disabled button explaining why                                                          | Replace with always-visible inline text or a help element outside the disabled control                                                                      |
| `outline: none` with no replacement                                                                  | Add a visible `:focus-visible` style, verified against every background it can sit on                                                                       |
| Hand-built modal reimplementing focus trap + Escape + backdrop                                       | Use `<dialog>` with `.showModal()` unless it genuinely can't fit the design                                                                                 |
| Manual `tabindex="-1"`/`aria-hidden` sprinkled across every background element to fake inert content | Apply the native `inert` attribute to the container once                                                                                                    |
| Custom dropdown/accordion with no `aria-expanded` sync, or a stale value                             | Toggle `aria-expanded` on the trigger alongside the actual open state; pair with `aria-controls`                                                            |
| `aria-label` placed on a decorative `<svg>` inside an icon button                                    | Move the label to the containing `<button>`/`<a>`; hide the SVG with `aria-hidden="true" focusable="false"`                                                 |
| Headless-library component (Radix/shadcn/Headless UI) rewritten to raw HTML during an audit          | Audit the library's configuration/composition first; only bypass it if it's provably not producing accessible output                                        |

---

## Part 3 — Reporting & Output Format

When auditing existing code, don't just narrate — format findings into a structured report.

### Severity Scale

- **HIGH** — prevents task completion, hides critical content from assistive technology, creates a keyboard trap, or is a systemic failure repeated across the codebase.
- **MEDIUM** — makes an interaction significantly harder or more confusing, but doesn't block it outright.
- **LOW** — isolated polish, minor semantic gap, or a refinement opportunity.

### Unverified Checks

If you can't execute an actual browser/runtime check (real accessibility-tree computation, live screen-reader output), list it explicitly under **Not Verified**. Never claim to have checked something you only inspected in source.

### Required Reporting Table

Group findings under the specific rule violated, ordered by severity:

| Severity     | Location            | Before       | After         | Why                                 |
| ------------ | ------------------- | ------------ | ------------- | ----------------------------------- |
| HIGH/MED/LOW | `path/to/file:line` | code snippet | fixed snippet | Violates [principle]: [user impact] |

### Final Verdict

- **Block** if any HIGH-severity issue remains.
- **Approve** only if zero HIGH issues exist.
- If nothing actionable was found, state: `"No accessibility issues detected."` — and list what was actually checked.

---

## Rule of Thumb

**Use the platform when it already solves the problem. Add complexity only when it provides a real accessibility benefit.**

Accessibility isn't about maximizing ARIA attributes or getting a scanner to report zero violations — it's whether the interface actually works for the people trying to use it.
