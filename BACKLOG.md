# BACKLOG

> Project issue tracker, grouped by when work happens. `/log-issue` files an item and
> `standards:backlog-sweep` checks it against the code. Closed items are in `BACKLOG-ARCHIVE.md`.
>
> Every open item ends with one `Placement:` line that matches its section: `now`, `milestone
> <name>`, `on touch <path>`, `trigger <event>`, or `unplaced`. File a new item under `## Unplaced`
> unless its placement is plain, and number it past the highest id here and in the archive. Close
> an item by moving it to the top of `BACKLOG-ARCHIVE.md`.

## Now

Live defects, worked before the next milestone.

## Milestones

In the order they run. A milestone's spec sweeps its items at design.

## On touch

Each item fires when a task changes the path it names, or when the event it names happens.

## Unplaced

Swept first. Each sweep places these items or drops them.

- [ ] **#10** Retire "the approval queue" in `DESIGN.md` and the theme comments `#improvement` `#survey` *(2026-11-21)*
  `DESIGN.md:253` gives "the approval queue" as the Plain app recipe's example, and `DESIGN.md:336` names it beside the fade-in rule. `theme/components.css:2` and `theme/fonts.css:2` say it in comments. The alignment spec's end state is that no live file holds a retired word, and its Survey task covered only `skills/survey/`. Left alone, sessions keep quoting the retired app as the house example: the evaluation answers in PR #13 quote these lines, which is why that PR's retired-names search matches its saved evidence. Found by the diff-reviewer on PR #13.
  Placement: unplaced.
- [ ] **#9** Add the person-read default to the authoring charter's audience table `#improvement` `#survey` *(2026-11-13)*
  `skills/survey/writing/authoring-charter.md:38-49` lists Google for developer docs and has no row for a page a person reads in a repo with no recorded rules. Geoff ruled on 2026-11-13 that `~/.claude/docs/voice/written-for-people.md` is the default there. The workstation's guide, router, global `CLAUDE.md`, and planner reference now say so (workstation backlog #91), and the charter is the one map that still omits it. Add the row, then release and vendor per the `survey` skill.
  Placement: unplaced.
- [ ] **#7** Add touch guidance for phone-width apps `#improvement` `#survey` *(2026-11-01)*
  Found in phonebook's voicemail prototype at 375px. `DESIGN.md` has no rule for touch targets, hover-only states, or form text size. `btn-sm` measured about 34px tall, and daisyUI's `input` measured 14.875px at phonebook's 17px root, which makes iOS Safari zoom on focus. Phonebook overrides both below `sm`. State a minimum target size, a 16px floor for field text, and a pressed state for anything that shows hover.
  Placement: unplaced.
- [ ] **#6** Give an audio player a treatment `#improvement` `#survey` *(2026-11-01)*
  Found in phonebook's voicemail messages prototype. `DESIGN.md` says nothing about audio, so the browser's native `<audio controls>` shows in rows and cards, with its own colors and shape. Phonebook uses the native control in both its greeting and message rows. Say whether the native control is the house default, and how it sits beside `btn-sm` controls.
  Placement: unplaced.
- [ ] **#5** Say how a destructive action repeats down a list `#improvement` `#survey` *(2026-11-01)*
  Found in phonebook's voicemail messages prototype. `DESIGN.md` makes a destructive button `btn btn-outline btn-error`, which assumes one on the screen. Three message rows gave three red outlines beside each row's Play, and the rule doesn't say whether a repeated row action stays red until its confirm step. Phonebook follows the rule as written. Add a line for the repeated case.
  Placement: unplaced.
- [ ] **#4** Style a plain `btn` inside `alert` `#bug` `#survey` *(2026-10-31)*
  Found in phonebook. Survey sets `.alert` to `--color-base-200`, and daisyUI 5's plain `.btn` uses the same color for its background with a border about 5% darker, so the button fills in like the alert behind it and reads as bold text (WCAG 1.4.11, borderline). Phonebook's Phones page key hold uses `btn btn-sm btn-outline` for the Clear action. Style a plain `.btn` inside `.alert` with a visible edge in `components.css`, or document `btn-outline` as the in-alert default in `DESIGN.md`.
  Placement: unplaced.
- [ ] **#3** Ship a text selection color `#bug` `#survey` *(2026-10-25)*
  Found in phonebook. Neither `survey.css` nor `components.css` sets `::selection`, so a saturated system blue shows, clashing with the muted ground and reading harsh in `survey-dark`. Phonebook's override in `src/app.css` sets `background-color: color-mix(in oklab, var(--color-primary) 28%, var(--color-base-100))` with `color: var(--color-base-content)`. Ship that rule in `components.css`.
  Placement: unplaced.

## Won't do
