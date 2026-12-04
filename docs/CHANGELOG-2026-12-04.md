# Changelog 2026-12-04: colored pills (additive only)

## Added selectors (`src/css/main.css`, `@layer wc.utility`, right after `.badge-primary`, same layer as `.badge`)

Each rule is `background: var(--wc-<family>-100); color: var(--wc-<family>-800); box-shadow: inset 0 0 0 1px var(--wc-<family>-300);`

- `.badge-amber`
- `.badge-blue`
- `.badge-cyan`
- `.badge-emerald`
- `.badge-fuchsia`
- `.badge-gray`
- `.badge-green`
- `.badge-indigo`
- `.badge-lime`
- `.badge-neutral`
- `.badge-orange`
- `.badge-pink`
- `.badge-purple`
- `.badge-red`
- `.badge-rose`
- `.badge-sky`
- `.badge-slate`
- `.badge-stone`
- `.badge-teal`
- `.badge-violet`
- `.badge-yellow`
- `.badge-zinc`

That is 22 selectors and nothing else. No existing selector, declaration, token, theme, mode, badge variant or
chip-picker rule was changed or removed: `tests/badge-families-test.py` diffs the committed `dist/wave-css.css` against
this build rule by rule (0 removed or changed, exactly 22 added).

## wc-chip-picker (`src/js/components/wc-chip-picker.js`)

- New: `<option data-color="indigo">` adds `badge-indigo` to that value's chips (editable and readonly).
- `WcChipPicker.COLORS` = the 22 families above; anything else (or no attribute) leaves the chip as it was.
- `badge-warning` (overlap) wins: an overlapping chip gets no color class.
- No change to the value JSON, events, keyboard, popover or styles. The focus ring is unchanged and verified visible on a colored chip.
- Header comment, `docs/wc-chip-picker.md`, `docs/wave-css-knowledge.json` (badgeClasses, badgeColorFamilies, chip-picker notes) and CLAUDE.md updated.

## Demos and tests

- `views/badge-families.html` (new); `views/chip-picker.html` gained a "Colored options" section.
- `tests/badge-families-test.py` (new, 21 checks): contrast, cascade, selector diff, chip picker, screenshots.
- `tests/chip-picker-detail-test.py`: the no-slots edit now uses a real click (the demo page got longer).

## Proof

- Contrast of `-800` text on `-100`, WCAG: amber 6.37, blue 7.15, cyan 6.49, emerald 6.78, fuchsia 7.08, gray 13.34, green 6.49, indigo 8.06, lime 6.52, neutral 13.88, orange 6.38, pink 6.71, purple 7.39, red 6.80, rose 6.68, sky 6.59, slate 13.35, stone 13.90, teal 6.73, violet 7.57, yellow 6.38, zinc 13.55. All pass 4.5:1, in 648 theme/mode/crisp states.
- Identical look in every theme, light, dark, crisp and OS mode; success/warning/danger/info/muted/primary/plain badges identical to the committed build in all 648 states.
- 216 screenshots (54 themes × light/dark × before/after, each on a fresh page load): `/tmp/badge-shots/{before,after}-<theme>-<mode>.png`.
- Chip-picker suites: chip-picker-test 50, unique 41, detail 34, all passing.
