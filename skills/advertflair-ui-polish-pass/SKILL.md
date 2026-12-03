---
name: "advertflair-ui-polish-pass"
description: "Additive polish pass on an already-shipped Advertflair screen: hierarchy folding, control fixes, hover states, one image-generation hero CTA. Never changes tokens, copy, fields or behaviour. Not for new builds."
---

# Advertflair UI polish pass (additive only)

This is for raising the finish on a screen that already works and already ships. It is not a redesign brief, not a design-system migration, and not for new surfaces (use `enterprise-design` / `advertflair-ux-motion` for those). Button tiers follow `advertflair-ux-motion` section 5c.

## Rule zero

Every change must be removable without the screen getting worse, and absent without the screen getting worse. If a proposed improvement only works by replacing something that currently works, it is out of scope for this pass.

When a requested polish would require touching the frozen layer below, stop and say so in one line. Do not do it anyway, do not do a "light version" of it, and do not fold it in silently alongside the approved work.

## The frozen layer (never changed in a polish pass)

- Palette hexes. You may add transparency, a border tint, a shadow or a gradient built from existing tokens. You may not introduce a new hue, retune an existing one, or swap light/dark defaults.
- Font family and the type scale. Weight and letter-spacing on a heading are fair game; a different typeface is not.
- Copy. Every label, helper line, error string and button word stays exactly as shipped, including capitalisation quirks like `ON_MODEL`. Rewriting copy is a separate request.
- What is on the screen. No field removed, no field added, no field reordered across steps. Folding a field into an accordion is allowed; deleting it is not.
- Field order within a group, route structure, URL params, form `name` attributes, component props and event payloads.
- Anything already approved by a client: locked brand surfaces, invoice templates, approved guides.

If the screen's current behaviour contradicts a rule in this file, the shipped behaviour wins and the rule is logged as a question, not applied.

## Token floor (Advertflair Flow Studio, live values)

Use these. Do not invent siblings.

```css
--bg:#f6f6fb;  --s1:#fff;  --s2:#f0edfa;  --h:#e9e5f7;
--br:rgba(17,13,38,.1);
--tx:#15121f;  --lt:#3c3750;  --m:#6a6580;
--in:#4934bc;            /* primary / purple */
--or:#fe2267;            /* accent / rose    */
--wn:#b45309; --ok:#15803d; --er:#dc2626;
--r:14px; --rs:8px;
--af-card-r-sm:16px; --af-card-r-md:24px; --af-card-r-lg:28px; --af-card-r-xl:36px;
--ease:cubic-bezier(.23,1,.32,1);
--sh-1:0 1px 3px rgba(17,13,38,.08),0 4px 12px rgba(17,13,38,.06);
--sh-2:0 12px 40px rgba(17,13,38,.14);
--sh-pop:0 6px 20px rgba(17,13,38,.12);
```

Derived values you may compose: `color-mix()` or `rgba()` of `--in` / `--or` for rings, tints and glows; `--sh-1` deepened to `--sh-pop` on hover. Nothing else.

## Corner canon

All cards use `corner-shape: squircle` with a `border-radius` fallback on the same rule, never plain rounding alone.

Nested radii are concentric and derived, never guessed:

```
inner = max(cardRadius - inset, cardRadius / 2)
```

A 24px card with 16px padding gets 12px children (`max(8, 12)`). Buttons inside that card use the same formula, so their corner centres sit on the card's.

## The seven moves

Apply only the ones the screen actually needs. Each names its own stop condition.

### 1. Order-of-operations folding

Structure the primary rail around the execution sequence, not around the data model. Each step is a card that is expanded, collapsed-with-summary, or folded.

- The active step is expanded. Completed steps collapse to a one-line summary plus a `Change` control. Steps not yet reachable stay folded.
- A collapsed step must show its state in the header (`1 garment · 2 refs`, `4:5 · Standard`), so folding never hides whether something is set.
- Advanced parameters live in a closed accordion inside their step, never as a separate section competing at the same level.

Stop if the steps are not genuinely sequential. Do not invent an order that the backend does not enforce: a user who can legitimately fill step 3 first must still be able to.

### 2. Panel search collapses to intent

Replace a persistent full-width search input inside a panel with a 32px ghost icon or a `⌘K` pill aligned to the section header. It expands inline or into a palette on click or `⌘K`, and collapses on `Escape` or on blur-when-empty.

Stop if search is the primary way users find one record among many on that panel (a long history or asset list). Frequency of use beats tidiness: a filter people hit every session stays visible.

### 3. Chevron rejoins its label

A dropdown trigger groups its label and chevron: `inline-flex; align-items:center; justify-content:center; gap:6px`.

Never `justify-content: space-between` across a wide trigger: the chevron strands on the far edge and stops reading as part of the control.

The single exception is a true split button: a primary action on the left, a `1px` divider, and the menu trigger centred in a fixed 40px right cap with its own `aria-label`.

### 4. Hover states match the action

Replace generic opacity fades with feedback that describes what the button does. Motion is 2px, duration 180-200ms, `--ease`.

| Category | At rest | On hover |
|---|---|---|
| Select / apply preset | 1px border | inner ring brightens, trailing icon `translateX(2px)` |
| Upload / add reference | dashed border | border goes solid, background warms, icon `translateY(-2px)` |
| Export / download | 1px border | highlight sweep, icon `translateY(2px)` |
| Destructive / reset | neutral | crimson border and text, zero lift |

The destructive rule is load-bearing: no forward momentum on anything that cannot be undone.

### 5. The finish line: image generation only (P1)

The lift + travelling conic border + bloom belongs to one category of action: starting an AI image generation (generate, regenerate, re-render, upscale, run variations). It means "this makes an image". Spent anywhere else it stops meaning anything, and the screen feels congested and heavy.

Not eligible, however primary they are: export, download, deliver, publish-to-client (these are P2, a standard solid primary), and create, new, add, save, invite, connect, upgrade, continue, next, and anything destructive. A screen with no image generation gets no hero CTA at all. A standard primary button is the correct ceiling there. Do not promote the nearest candidate to fill the slot: an empty slot is the intended result, not a gap to close.

On top of eligibility:

- Gated. Where the action spends credits, it renders quiet and disabled (static grey, no border, bloom or motion) until the approval condition is met, then lights up. A perpetual animation on an ungated money button reads as pressure, not confidence.
- One at a time. If two eligible actions are in view, the primary one keeps the treatment and the other demotes to a standard primary button.
- Never destructive, gated or not.

Correct implementation. Both of these are required, and both are commonly got wrong:

```css
/* 1. inherits:true - otherwise ::before never receives the animated angle
      and the bloom freezes at 0deg while the border turns. */
@property --ba { syntax:"<angle>"; initial-value:0deg; inherits:true }

/* 2. bloom on an isolated wrapper, not on the button.
      transform on :hover creates a stacking context, which drags a
      z-index:-1 pseudo-element on top of the button face. */
.cta-wrap{position:relative;display:inline-flex;isolation:isolate;
  --ba:0deg;animation:ba 4.2s linear infinite}
.cta-wrap::before{content:"";position:absolute;inset:-3px;border-radius:16px;
  background:conic-gradient(from var(--ba),transparent 18%,
    var(--or) 42%, var(--in) 58%, transparent 82%);
  filter:blur(15px);opacity:.32;z-index:-1;transition:opacity .22s,filter .22s}
.cta-wrap:hover{animation-duration:2s}
.cta-wrap:hover::before{opacity:.62;filter:blur(20px)}

.cta-hero{display:inline-flex;align-items:center;justify-content:center;gap:9px;
  padding:15px 26px;border:1.5px solid transparent;border-radius:14px;
  corner-shape:squircle;color:#fff;font-weight:600;
  background:linear-gradient(#211749,#211749) padding-box,
    conic-gradient(from var(--ba),transparent 18%,
      var(--or) 42%, var(--in) 58%, transparent 82%) border-box;
  box-shadow:inset 0 1px 0 rgba(255,255,255,.18), var(--sh-1);
  transition:transform .18s cubic-bezier(.22,1,.36,1), box-shadow .18s ease}
.cta-hero:hover{transform:translateY(-2px);
  box-shadow:inset 0 1px 0 rgba(255,255,255,.24),0 10px 26px rgba(73,52,188,.3)}

@keyframes ba{ to{ --ba:360deg } }

@media (prefers-reduced-motion: reduce){
  .cta-wrap{animation:none}
  .cta-wrap, .cta-wrap:hover{ --ba:135deg }   /* static gradient, glow stays */
  .cta-hero{transition:box-shadow .18s ease}
  .cta-hero:hover{transform:none}
}
```

### 6. Log walls collapse into summaries

A panel of near-identical rows with clipped text is noise occupying hierarchy. Collapse it to a grouped summary (`Today · 12 runs · 9 succeeded`) that expands on demand, and group the expanded view by day or by status.

Stop if rows are individually actionable at a glance. Then fix the row instead: give it a status chip, truncate the middle rather than the end, and keep the identifying token (SKU, model) always visible.

### 7. Density before decoration

Before adding any treatment, check whether the screen's problem is spacing. A flat form of equal-weight fields usually needs grouping and a size step between section titles and field labels, not more colour.

### 8. Cards meet the card contract

Bring shipped cards onto the contract in `advertflair-information-hierarchy` (section 4): media → status chip → title (2 lines max) → one meta line → actions. Allowed in a polish pass, because nothing is removed:

- The card body becomes the click target for the action it already has (open, view); the same button stays reachable in a ⋯ menu.
- Secondary buttons (star, rename, move, archive, edit) move into a ⋯ menu that shows on hover and focus. Every one stays reachable by mouse and keyboard.
- Words already shown ("TEST ONLY", "Active", "Unfiled") render as chips instead of eyebrow text, with the same words.
- Zeros render muted; needs-you counts get the purple outline. Long IDs and timestamps fold into a drawer or tooltip.
- Placeholder thumbnails become a short strip or a mosaic of existing images; images switch to `object-fit: cover`.

Needs owner approval first (it hides visible text): dropping an eyebrow that repeats the title, shortening button labels (the full name moves to `aria-label`), relative dates in place of full timestamps. Stop if a card's buttons are each used every session: frequency beats tidiness, so they stay visible.

## Accessibility floor (not optional, not additive)

These hold even when a rule above would look better broken.

- Real `<button>`, `<a href>`, `<input>` + `<label>`. Never `role` + `onClick` on a div or span.
- `aria-label` on every icon-only control. Decorative SVG gets `aria-hidden="true"`.
- Touch targets at least 44px, including the split-button cap.
- Body and label text at 4.5:1; 11px grey labels must pass, not nearly pass.
- A collapsed step is reachable and operable by keyboard; `aria-expanded` reflects its state.
- Everything in move 4 and move 5 has a `prefers-reduced-motion` branch that keeps the colour change and drops the movement.
- Focus-visible rings are never removed to make a hover state cleaner.

## Pre-merge checklist

Run this before opening the PR. Any "no" blocks the merge.

1. Diff contains zero changes to hex values, font stacks or copy strings.
2. Every field present before is present after; same names, same payload.
3. Every control the mouse can reach, the keyboard can reach, in the same order.
4. With `prefers-reduced-motion: reduce`, nothing moves and nothing disappears.
5. With CSS disabled, the step order still reads correctly from the markup.
6. Every `.cta-hero` in the diff sits on an image-generation action; at most one renders per screen state, and screens without one render none. Export, download and deliver use the standard primary button.
7. No `.cta-hero` on a destructive action; none on an ungated spend action.
8. Screen reader announces each collapsed step's summary, not just its title.
9. At 390px width, the rail stacks and no panel scrolls horizontally.
10. Lighthouse accessibility score is equal or higher than before the pass.
11. Every card touched follows the card contract, and every action moved into a ⋯ menu or drawer is still reachable by mouse and keyboard.

## Handing it over

Report what you changed as a list of moves applied and moves declined with the reason. A move declined because the screen did not need it is a good outcome, not a gap: say so plainly rather than finding something to apply.
