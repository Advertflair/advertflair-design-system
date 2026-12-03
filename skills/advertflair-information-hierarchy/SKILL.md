---
name: "advertflair-information-hierarchy"
description: "Design thinking and information hierarchy for every Advertflair page, card and list: what the user decides first, one fact once, state as chips, scale to 200 items. Use when building, auditing or reorganizing any screen."
---

# Advertflair information hierarchy and design thinking

v2.0 | 2026-12-02 | review quarterly. (v2.0: design-thinking questions, card contract, scale rules, status display, Flow Studio card review added. v1 method, page rules and guardrails kept.)

Rank what is on a page by when the user needs it, not by what the data model holds. Every page answers three questions in order: what do I do here, what do I need to give, what happens when I commit. For pages that list work, it answers: what needs me, where was I, where does each item stand.

Ownership, so the skills never fight:
- This skill owns hierarchy: what goes where, in what order, at what weight, and what moves into a menu, drawer or popover.
- `advertflair-ux-motion` owns interaction, motion and button tiers (P1 image generation only).
- `enterprise-design` / `frontend-design` own colour, type and geometry (squircle, concentric radii).
- `advertflair-ui-polish-pass` owns additive changes to shipped screens.

## 1. Design thinking: five questions before any layout

Ask them in this order, for every page and every card. Write the answers down before drawing anything.

1. **What does the person need to decide or do here?** That goes first and largest. Everything else supports it.
2. **What is the one thing each card is about?** That is the title. It appears once. Nothing else on the card repeats it.
3. **What state is it in, and what happens next?** State is a chip or a progress bar. The next step is named ("1 candidate to pick"), never explained in a paragraph.
4. **What is reference, not decision?** IDs, timestamps, revisions, caveats and audit text go into a drawer, a ⋯ menu or an ⓘ popover. They stay reachable, they stop competing.
5. **Will this still work with 200 items?** If not, it is a table or a grouped list, not a stack of cards.

**The 3-second test:** someone scanning the page for three seconds can say what needs them, where each item stands, and what to click. If they cannot, the hierarchy is wrong, whatever the styling.

**Group, don't label.** When the same word appears on most cards ("Unfiled", "Active", "TEST ONLY"), it is a grouping or a filter, not a label. Move it to a section heading, a tab or a default with no chip.

**Show, don't explain.** If a paragraph describes a state ("0 distinct approved files across the full frozen scope"), replace it with the number, chip or bar that shows it, and move the explanation to ⓘ.

## 2. Method (run per page, never copy another page's layout)

1. Name the page's one job in a sentence. If you need two sentences, the page has two jobs: flag it.
2. Inventory every element on the page: fields, controls, notices, lists, figures, buttons.
3. Tag each element: Task (needed to do the job), Status (where things stand), Reference (looked at, not acted on), Commit (cost, approval, the action), Secondary path, Page notice.
4. Rank Task elements: required inputs, then direction, then output settings, then optional extras. Use the backend's real order; never impose an order the backend does not enforce.
5. Lay out: Task in the main column in rank order, Reference in the side column, Commit at the end of the Task column, Secondary paths after Commit and lighter, Page notice above everything once.
6. Apply the card contract (section 4) to every card, and the scale rules (section 6) to every list.
7. Tier every button (P1 image generation only, one per screen; P2 primary; P3 secondary; P4 tertiary; destructive).
8. Wireframe first. Write a one-line before/after per change with its reason, and get approval before touching a shipped page.

## 3. Page rules

- One job per page, stated once at the top: headline plus one line. Reference figures (balance, top up) sit top right as a glance.
- Task and reference never interleave.
- Commit zone (cost, approval, P1) stays together at the end of the task, ideally as one card.
- Secondary paths come after the commit, in a lighter card (dashed) with a P3 button.
- A notice that changes the meaning of the whole page sits above everything, once, and stays slim (one line, about 32px).
- Use width before height: cards of similar weight go in a two-column grid that stacks on phones. Balance column heights; no card ends beside a hole.
- **Hubs and dashboards:** lead with "what needs me" (a pipeline strip ordered by stage, the stages that need the user outlined), then "where was I" (recent work), then start paths. Never two metric blocks with overlapping meaning.
- **One navigation for one destination.** A link that is already in the sidebar does not repeat as a header button.
- **One tab system per job.** Tabs follow the order the work happens and may be numbered (1. Requirements · 2. Coverage · 3. Delivery). A report that only filters another tab becomes a filter inside it, not a page.
- **Filters with five or fewer options are visible tabs with counts**, not a dropdown. View switches (Grid / List / Folders) are one segmented control, remembered per person.
- Floating helpers (Ask Ava, chat orbs) never cover content: collapse to a 48px pill and reserve the gutter.

## 4. Card contract (every card, every page, every app)

1. **Order:** media → status chip(s) → title (2 lines max, clamped) → one meta line → actions.
2. **Each fact appears once.** Data-type and state words become chips, or disappear when they are the default ("Active" needs no chip). An eyebrow never repeats the title.
3. **The card is the button.** Clicking the card opens it. Secondary actions (star, rename, move, archive, edit) go in a ⋯ menu that also shows on hover and focus. A visible button appears only for the real next step.
4. **No empty media.** Use the first saved image, a mosaic of child items (up to four), or a short 16:7 strip. Never a large placeholder box with a word in it. Images fill their box (`object-fit: cover`); no letterbox bands.
5. **Numbers lead, zeros recede.** Non-zero counts are bold in ink, zeros are muted grey, anything that needs the user gets a purple outline.
6. **Disclaimers move to ⓘ.** One popover per section for caveats. Never repeated under each card.
7. **Dates are relative in the UI** ("2 days ago", "Nov 30"), with the full timestamp in a tooltip. No seconds, no ISO strings, local time only.
8. **Grammar is real.** "1 garment", "2 garments"; never "garment(s)" or "1 garments".
9. **Short visible labels, full accessible names.** "Edit" on screen; "Edit variant TEST-COVERAGE-c075761f" in `aria-label`.
10. **Three text levels at most:** title (14-17px semibold), label (13.5px), meta and help (12.5px grey). Needing a fourth means the card does two jobs: split it.

### Step cards (forms and composers)

- Header: step number, title, Required or Optional tag; when collapsed, a state summary (`1 garment · 2 refs`) and a Change control.
- Body: related controls grouped; short fields paired, long text full width; 2 to 5 options as icon option buttons, 6 or more as a dropdown; uploads as one row of tiles.
- Help: one line at most, under the thing it explains.
- Finished steps collapse; unreachable steps stay folded; advanced settings sit in a closed accordion inside their step.

## 5. Status and data display

- **State is a chip.** Colour plus a word, never colour alone: green ready or succeeded, amber in progress or warning, red failed or overdue, grey draft or default, purple needs you.
- **Progress is a bar or a stage strip.** A multi-stage process (plan → generate → previz → artists → QC → delivery) shows as segments with the current stage named and its next action underneath.
- **Lead with one progress line**, then the breakdown: "0 of 5 views production-ready" plus a bar, then the totals.
- **Totals are filters.** Clicking "Missing source" filters the grid below. A total that does nothing should not look selected.
- **Matrices use compact cells.** 22px colour squares with a legend and a hover that says how to fix it; grouped column headers (channel → view) instead of repeating the parent under each column.
- **Readiness is a checklist,** ✓ and ✕ lines, not prose.
- **Records with several statuses are table rows with one chip per status** (send · receiver · product page), so the table scans in a second.

## 6. Lists and scale

- **Up to about 20 items:** cards are fine. **Beyond that, or anything that grows** (catalogs, deliveries, history): a table with sortable columns, a 40px thumbnail, one ⋯ per row, and row click to open.
- **Group long lists** by date (This week, Earlier this month, Older), project or status, not by labelling every item.
- **One row per case, not per run;** repeats grouped with a count. Identical names stack with "×4".
- A row reads left to right by importance: identity (title), context (meta), state (chip), number (credits, counts).
- A wall of near-identical rows collapses to a summary line that expands on demand, unless rows are acted on one at a time.
- **Parent and children:** a parent is a collapsed header row (thumbnail, name, child count, updated, ⋯) and its children are a table. Metadata, IDs (with copy buttons) and usage history live in a side drawer opened from the row.
- **Folder and tree views show only the tree.** Expanding a folder shows its items inline; never render the full flat list underneath as well.
- **Selection** shows a bar pinned to the bottom ("2 of 20 selected · Check plans") that appears only once something is selected.
- Every list has an empty state that says what to do next, with the button to do it.

## 7. Guardrails on shipped pages

- Design only: no change to features, functions, routes, URL params, form field names, payloads, props or events. Every action that existed must stay reachable, even if it moves into a menu or drawer.
- Copy stays as shipped unless the owner approves a copy change; client-approved surfaces are not touched. Moving existing words into a chip, tooltip or drawer is a layout change, but hiding visible text needs the owner's approval.
- Moving a field between steps needs explicit approval; folding it into an accordion does not remove it.
- Wireframes before code. Ship to a protected Preview first; promote to production only on the owner's go.

## 8. Worked examples

### Flow Studio composer (Dec 2026)

| Area | Before | After | Why |
|---|---|---|---|
| Page order | 11 equal fields, search first | 4 numbered cards: Garment, Direction, Output, Client guide | Ordered by what the job can't run without |
| Search | Full-width field at top | Paired with SKU in Garment | Shortcut to a garment, not step 1 |
| Uploads | Stacked file fields | One row of four tiles, required highlighted | A third of the height, required is obvious |
| Shot, ratio, quality | Three dropdowns | Icon option buttons | Choices visible without opening |
| History | 20 clipped strings | 5 grouped rows with status pills and credits | Scan by case, status by colour |

### Flow Studio card review (Dec 2026)

| Page | Before | After | Rule |
|---|---|---|---|
| Studio Hub | Eyebrow repeats title; titles wrap to 3 lines | Title once, Test chip, next-step chip, "6 blocks · 2 days ago" | Card contract 2 |
| Studio Hub | 10 metric tiles in two unrelated groups, zeros as loud as 41 | One pipeline strip by stage, needs-you outlined, zeros grey | Page rules: hubs; contract 5 |
| Projects | "Unfiled canvas" on ~30 cards, ~80 buttons | Date-grouped sections, card click opens, ⋯ menu | Group, don't label; contract 3 |
| Projects | Folders view renders the full grid again below | Tree only, folders expand inline | Lists: folder views |
| Products | One product fills the screen; 6 buttons spell full names; UUIDs in view | Collapsed product row + variants table; IDs in a drawer; short labels with `aria-label` | Lists: parent and children; contract 9 |
| Production shoots | 24px light titles, no image, stage or due date | Garment strip, 6-segment stage bar, next action, due chip | Status: stage strip |
| Coverage | Two tab systems; wide "Missing source" buttons; 3 disclaimer paragraphs | One page, numbered tabs, progress line, totals as filters, 22px cells, ⓘ | Page rules: tabs; Status |
| Delivery | Key: value prose per delivery | Table row with send / receiver / PDP chips; evidence drawer | Status: multi-status rows |

## 9. Review checklist (any "no" blocks the merge)

- [ ] The page's one job is stated in one line, and the 3-second test passes.
- [ ] Every card follows media → chip → title → meta → actions.
- [ ] No text appears twice on a card; no title runs past 2 lines at 1440px.
- [ ] At most one visible secondary button per card; everything else is in ⋯ and still reachable by keyboard.
- [ ] No empty media boxes; images fill their box.
- [ ] State is shown as chips or bars; next steps are named.
- [ ] Zeros are muted; needs-you items are outlined.
- [ ] Caveats live in ⓘ; no paragraph longer than two lines sits between the header and the first record.
- [ ] Lists that can exceed 20 items have a table or grouped view; folder views do not duplicate the flat list.
- [ ] One tab system per job; no duplicate navigation in the header.
- [ ] The P1 glow appears only on image generation (per `advertflair-ux-motion`).
- [ ] Floating helpers and banners cover nothing at 1440, 720 and 390px.
- [ ] Every action that existed before still works; no route, field or payload renamed.

## Hand-over

Per page: moves applied, moves declined with the reason, and anything that needed approval. A page that needed no change is a good outcome.
