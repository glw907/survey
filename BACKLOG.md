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

- [ ] **#10** Retire "the approval queue" in `DESIGN.md` and the theme comments `#improvement` `#survey` *(2026-11-21)* *(swept 2026-11-30)*
  `DESIGN.md:253` gives "the approval queue" as the Plain app recipe's example, and `DESIGN.md:336` names it beside the fade-in rule. `theme/components.css:2` and `theme/fonts.css:2` say it in comments. The alignment spec's end state is that no live file holds a retired word, and its Survey task covered only `skills/survey/`. Left alone, sessions keep quoting the retired app as the house example: the evaluation answers in PR #13 quote these lines, which is why that PR's retired-names search matches its saved evidence. Found by the diff-reviewer on PR #13. The answers in `skills/survey/evals/results/2026-11-21/` quote `DESIGN.md` too, so the retired-names search should exclude that whole folder, as 71f15ef already does for its README. Release it together with #9.
  Placement: now.
- [ ] **#9** Add the person-read default to the authoring charter's audience table `#improvement` `#survey` *(2026-11-13)* *(swept 2026-11-30)*
  `skills/survey/writing/authoring-charter.md:38-49` has no row for a page a person reads in a repo with no recorded rules, and `:25-26` and `:65-66` say a project that declares no audience gets nothing automatic. Geoff ruled on 2026-11-13 that `~/.claude/docs/voice/written-for-people.md` is the default there (workstation backlog #91). Add the row, and reword both passages so this default is their one stated exception. Then release and vendor per `skills/survey/releasing.md`.
  Placement: now.
- [ ] **#4** Style a plain `btn` inside `alert` `#bug` `#survey` *(2026-10-31)* *(swept 2026-11-30)*
  Found in phonebook. Survey sets `.alert` to `--color-base-200`, and daisyUI 5's plain `.btn` fills with the same color. Its border is that fill darkened by `--depth` × 5%, and Survey's `--depth: 0` makes the border match the fill, so the button has no edge on the alert and reads as bold text (WCAG 1.4.11, borderline). Phonebook's Phones page key hold uses `btn btn-sm btn-outline` for the Clear action. Style a plain `.btn` inside `.alert` with a visible edge in `components.css`, or document `btn-outline` as the in-alert default in `DESIGN.md`.
  Placement: now.
- [ ] **#3** Ship a text selection color `#bug` `#survey` *(2026-10-25)* *(swept 2026-11-30)*
  Found in phonebook. Neither `survey.css` nor `components.css` sets `::selection`, so a saturated system blue shows, clashing with the muted ground and reading harsh in `survey-dark`. Phonebook's override in `src/app.css` sets `background-color: color-mix(in oklab, var(--color-primary) 28%, var(--color-base-100))` with `color: var(--color-base-content)`. Ship that rule in `components.css`. Apps without daisyUI copy the selection rule themselves, per `DESIGN.md:267`, because `survey-vars.css` won't include it.
  Placement: now.

## Milestones

In the order they run. A milestone's spec sweeps its items at design.

1. `phonebook-findings`: design rulings from phonebook's voicemail prototype.

### phonebook-findings

Design rulings from phonebook's voicemail prototype.

- [ ] **#7** Add touch guidance for phone-width apps `#improvement` `#survey` *(2026-11-01)* *(swept 2026-11-30)*
  Found in phonebook's voicemail prototype at 375px. `DESIGN.md` has no rule for touch targets, hover-only states, or phone widths, and `theme/components.css:141-151` and `:200-204` set no field text size. `btn-sm` measured about 34px tall, and daisyUI's `input` measured 14.875px at phonebook's 17px root, which makes iOS Safari zoom on focus. Phonebook overrides both below `sm`. State a minimum target size, a 16px floor for field text, and a pressed state for anything that shows hover.
  Placement: milestone phonebook-findings.
- [ ] **#6** Give an audio player a treatment `#improvement` `#survey` *(2026-11-01)* *(swept 2026-11-30)*
  Found in phonebook's voicemail messages prototype. `DESIGN.md` says nothing about audio, so the browser's native `<audio controls>` shows in rows and cards, with its own colors and shape. Phonebook uses the native control in both its greeting and message rows. Say whether the native control is the house default, and how it sits beside `btn-sm` controls.
  Placement: milestone phonebook-findings.
- [ ] **#5** Say how a destructive action repeats down a list `#improvement` `#survey` *(2026-11-01)* *(swept 2026-11-30)*
  Found in phonebook's voicemail messages prototype. `DESIGN.md:163` makes a destructive button `btn btn-outline btn-error`, which assumes one on the screen. Three message rows gave three red outlines beside each row's Play, and the rule doesn't say whether a repeated row action stays red until its confirm step. Phonebook follows the rule as written. Add a line for the repeated case.
  Placement: milestone phonebook-findings.

## On touch

Each item fires when a task changes the path it names, or when the event it names happens.

## Unplaced

Swept first. Each sweep places these items or drops them.

- [ ] **#11** Terrain hero from elevation data `#improvement` `#survey` *(2026-11-30)*
  A design idea for Survey's contour signature (`DESIGN.md:35`): generate a hero from real elevation data instead of a drawn contour pattern. Moved from cairn-themes #4.
  Placement: unplaced.

## Won't do
