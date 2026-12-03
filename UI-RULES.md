# Advertflair UI rule book

v1.0 | 2026-12-03 | review quarterly.

One page that states every UI rule agreed between mid-November and early December 2026, and says which file owns each one. If this page and a skill disagree, the skill named as owner wins and this page gets fixed.

These rules are for application UI: dashboards, portals, tools, the Flow Studio app. Marketing pages follow `DESIGN-SYSTEM-GUIDE.md` and `PATTERNS.md`, and may be more expressive.

## 1. Who owns what

| Topic | Owner | Where |
|---|---|---|
| Colour, type, tokens, components | `enterprise-design` | `skills/enterprise-design/` |
| Card and surface geometry (squircle, concentric radii) | This page, section 2 | `af-geometry.css` |
| Interaction, motion, hit targets, button tiers | `advertflair-ux-motion` | `skills/advertflair-ux-motion/` (sections 5b, 5c) |
| What goes where on a page or card | `advertflair-information-hierarchy` | `skills/advertflair-information-hierarchy/` |
| Additive changes to a screen that already ships | `advertflair-ui-polish-pass` | `skills/advertflair-ui-polish-pass/` |
| In-app assistants and chat | `advertflair-ai-chat-ui` | `skills/advertflair-ai-chat-ui/` |
| Client colours and fonts | Brand layer | `brand/` |

## 2. Card and surface geometry

"Card" here means any rounded container: card, tile, panel, modal, drawer, bottom sheet.

### The four rules

1. **Squircle corners, never plain rounding alone.** A squircle is a corner with continuous curvature, the shape used on iOS app icons. Always write `border-radius` and `corner-shape: squircle` on the same rule. In Figma, the equivalent is corner smoothing of about 60%.
2. **Nested radii are concentric and derived.** Anything rounded inside a card takes its radius from the card: `inner = cardRadius - inset`, where inset is the gap between the card's edge and that element (normally the card's padding). No hand-picked radius inside a card.
3. **Never below half the card's radius.** `inner = max(cardRadius - inset, cardRadius / 2)`. A deeply inset element stops at half the card's radius.
4. **Buttons use the same formula.** A button inside a card has no radius token of its own. Its corner is drawn around the same centre as the card's corner, and follows the card if the card's radius changes.

Worked examples:

| Card radius | Inset | `cardRadius - inset` | Floor | Children get |
|---|---|---|---|---|
| 28px | 20px | 8px | 14px | 14px |
| 24px | 16px | 8px | 12px | 12px |
| 24px | 12px | 12px | 12px | 12px |
| 36px | 16px | 20px | 18px | 20px |

Card radius steps: `--af-card-r-sm: 16px`, `--af-card-r-md: 24px`, `--af-card-r-lg: 28px`, `--af-card-r-xl: 36px`.

### Corners in motion

- Press and hover use `transform` only (`scale(.97)`, `translateY(-2px)`). Never fake a press by changing the radius.
- Do not animate the radius on anything used constantly. Where a transition must change it, both ends follow the formula.
- A thumbnail that grows into a detail view keeps squircle corners throughout.

### Implementation rules

These came out of applying the canon to a live app. `af-geometry.css` follows all of them.

1. **Geometry only.** A geometry change touches corner shape and radius. Colour, type, padding, navigation and motion stay as they are.
2. **Keep specificity low.** Put the list of controls inside `:where()`. A plain `:is()` list takes the weight of its heaviest entry and then overrides every pill, avatar and utility radius in the card.
3. **Name the controls.** No blanket `button` or `img` selector. Icon buttons, switches, colour swatches, avatars, checkboxes, radios, range sliders, navigation pills and graph ports keep their own shape.
4. **Text-like inputs only.** List the input types that should follow the formula (text, search, email, url, tel, password, number). Do not catch file, colour or button inputs.
5. **Every `var()` gets a fallback.** A utility class used outside a card would otherwise make the whole declaration invalid, and the radius would reset to 0.
6. **Bordered cards subtract the border.** A cover image flush to a bordered card's edge uses `cardRadius - borderWidth`, or a hairline of background shows at the corner.
7. **Check small controls.** At 12px, any control under about 24px tall turns into a pill. Look at small buttons before shipping.
8. **Check a browser without `corner-shape`.** It draws ordinary round corners at the same radius, which look rounder at 24 to 36px.
9. **One stylesheet, loaded everywhere.** If part of the app renders in its own document or a shadow root, load the same file there. Do not fork the values.
10. **Migrate in named steps.** Say which surfaces were moved. Never claim every nested legacy panel was migrated unless each was checked.
11. **The formula is an optical rule.** With the half-radius floor applied, inner and outer arcs are no longer exactly concentric. Do not describe the result as mathematically exact.

Reject in review: a fixed radius token on anything inside a card; an inner radius larger than its card's or below half of it; round corners on one element and squircle on its sibling; a transition that breaks the corner relationship.

## 3. Button tiers and the glow

Every button has a tier, set by what it does.

| Tier | What it is | Treatment |
|---|---|---|
| P1 | Starts an AI image generation: generate, regenerate, re-render, upscale, run variations | Lift + travelling conic border + bloom. At most one per screen state. |
| P2 | The screen's primary action when it is not image generation: save, continue, export, download, deliver, publish | Standard solid primary. |
| P3 | Secondary actions and secondary paths | Outline or quiet fill. |
| P4 | Cancel, back, dismiss | Ghost or text. |
| Destructive | Delete, reset, anything that cannot be undone | Neutral at rest, red on hover, zero lift. Never P1. |

- **The glow is for image generation only.** It was narrowed on 2 December 2026: export, download and deliver used to qualify and no longer do. On every primary button it is distracting and overpowering.
- **A screen with no image generation has no glowing button.** That is the intended result.
- **A button that spends credits stays quiet until its approval condition is met,** then lights up.
- **Reduced motion:** the border stops turning and the lift is dropped. The static gradient stays.

Owner: `advertflair-ux-motion` section 5c. Reference CSS: `advertflair-ui-polish-pass`, move 5.

## 4. Information hierarchy

Rank what is on a page by when the person needs it, not by what the data model holds. Full rules: `advertflair-information-hierarchy`.

- **Five questions before any layout:** what does the person decide here; what is each card about; what state is it in and what happens next; what is reference and not decision; will it work with 200 items.
- **The 3-second test:** a person scanning the page for three seconds can say what needs them, where each item stands and what to click.
- **Card contract:** media, then status chip, then title (two lines at most), then one meta line, then actions. Each fact appears once. The card itself is the click target, and secondary actions sit in a "more" menu.
- **State is a chip or a bar,** with a word as well as a colour. Zeros are muted. Items that need the user are outlined.
- **Caveats go behind an info icon,** once per section, not under every card.
- **Beyond about 20 items, use a table or a grouped list.** Group long lists by date, project or status.
- **One navigation per destination and one tab system per job.** Five or fewer filter options are visible tabs with counts.
- **Floating helpers cover nothing.**

## 5. Polish pass on shipped screens

For a screen that already works. Full rules: `advertflair-ui-polish-pass`.

- **Rule zero:** every change can be removed without the screen getting worse.
- **Frozen:** palette, typeface and type scale, copy, the set of fields and their order, routes, form names, props and payloads, and anything a client approved.
- **The moves:** fold steps in the order the work happens; collapse panel search to an icon unless it is the main way to find a record; keep a dropdown's chevron next to its label; match hover feedback to the action; one P1 button; collapse log walls into summaries; fix spacing before adding decoration; bring cards onto the card contract.
- **Accessibility floor:** real buttons, links and labelled inputs; 44px touch targets; 4.5:1 text contrast; focus rings never removed; a reduced-motion branch for every hover and glow.

## 6. Craft rules

- **Tinted neutrals.** No pure black or pure white on large surfaces.
- **Hairline borders before heavy shadows.** A 1px translucent border with a 1px top highlight.
- **Restrained accents.** Saturated brand colour is for primary actions and active status.
- **Tabular numerals** wherever numbers appear, so values align and do not jitter.
- **Monospace for IDs, tags and code.**
- **One icon set:** Lucide, 1.5px stroke.
- **No blank data views.** Every list has an empty state that says what to do next, and loading uses skeletons that match the layout.
- **Light theme is the default,** with a dark toggle. Client-facing pages default to light.

## 7. How a UI change ships

1. Wireframe first, with a one-line before and after for each change, and get approval.
2. Design only, unless features were approved separately: no change to functions, routes, fields or payloads. Every action that existed stays reachable.
3. Ship to a protected Preview. Check 1440, 720, 390 and 320px wide, light and dark, keyboard only, and reduced motion.
4. Promote to production only on the owner's go.
5. Hand over a list of moves applied and moves declined, with reasons.

## 8. Open questions for the owner

These are not decided. The current default is stated for each.

1. **Marketing `shiny-cta`.** The glow rule is written for application UI. The marketing button in `advertflair-design-system.css` and `PATTERNS.md` is unchanged. Default: marketing keeps it.
2. **Pill controls.** Inside a card, buttons follow the concentric formula. Default: `--r-control` and `.pill-button` still apply to controls outside a card.
3. **Base radius.** `--radius` and `--r` stay at 14px for existing components. Default: only surfaces moved to `.af-card` use the `--af-card-r-*` steps.

## 9. Change log

| Date | Change |
|---|---|
| 2026-12-03 | Rule book created. Added `af-geometry.css`, the information hierarchy skill (v2.0) and the polish pass skill. Motion skill to v1.2 (sections 5b and 5c). Geometry canon added to `enterprise-design`. |
| 2026-12-02 | Glow narrowed to image-generation buttons only. Information hierarchy v2.0. |
| 2026-11-30 | Card canon set: squircle corners and concentric derived radii. Craft rules added. |
| 2026-11-16 | UX and motion standard, client brand layer and AI chat kit merged to `main`. |
