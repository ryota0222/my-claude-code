---
name: "ui-design-base"
description: "Design rules that keep UI from looking like AI slop when creating or revising screens (Figma, HTML, React). Decide before building; color, type, spacing, charts, images, states, Japanese copy; review after."
---

# UI design base (preventing AI slop)

AI-made screens look "AI-made" not because they are badly done, but because every value is averaged into a safe default. This skill exists to avoid using defaults without a reason, to hold to the decisions that were made, and to critique the result after building it.

Screen composition (how work is split into screens, list vs. detail, task-oriented vs. object-oriented) is **not** decided here. Decide that per app. This skill covers the visual and copy rules that apply whatever the composition.

**Precedence**: if the project already has design rules (a Mantine or other theme, `.claude/rules/design-*.md`, a `DESIGN.md`), their values and components win. Use this skill for how to decide, for what those rules do not cover, and for the review. Never introduce a second scale (spacing, type, radius) next to the project's own.

For generic, English-centric slop detection, it is fine to combine this with Impeccable, ui-craft, or Vercel's web-design-guidelines. This skill adds what those lack: rules for Japanese-language screens and fine-grained rules learned from real review sessions.

## 1. Decide before building

Before building any screen, decide and write down the following (in a `DESIGN.md`, the requirements doc, etc.). Undecided values drift to the average of defaults.

- **Users and context**: who uses it, on what device, in what situation (one-handed, outdoors, for hours, first time, etc.)
- **Direction**: calm and business-like, or expressive. Name 2–3 reference design systems or real products and state what you borrow from each
- **Color**: the accent color and exactly where it is used; the semantic colors (success, error, warning)
- **Type**: typefaces per role (headings, body, numbers) and the size scale
- **Spacing and corner radius** scales

Rules for deciding:

- If the user gave no direction, start from the conventions of the platform the product lives on, in a calm tone. Do not choose an expressive direction on your own; mention it in one line as an alternative instead
- If you use a default (a library's initial palette, Inter, a purple or indigo accent, a cream background, etc.), write down why. If there is no reason, choose again
- Do not build from imagination on vague requests like "make it better" or "make it modern". Research existing design systems and real screens, then propose options with grounds
- When changing direction significantly, build 2–3 options side by side and let the user choose. Show rather than describe
- Do not copy the physical look of real-world objects (paper forms, shelf labels, physical tags); it reads as old and heavy. Borrow only the information order
- Decisions that come down to taste (product name, icon, brand color, overall direction) are not yours to settle alone: show 2–4 candidates side by side. For app and menu bar icons, use the `application-icon-design` skill

Following the platform means: its system typeface, its standard accent and controls, and the ways of working its users already expect (menus, shortcuts, light and dark). Take these from the platform's own guidelines (Apple Human Interface Guidelines, Material Design, Fluent) rather than inventing a look. A product that sits next to the user's other apps should look like it belongs there

## 2. Color

- One accent color. Restrict it to decided places (primary button, links, progress, selected state). Do not paint headings or large areas with it
- Semantic colors are only success (green), error (red), and warning. Never use them as decoration. Make sure the accent does not collide with a semantic color (e.g. a red accent)
- To communicate success or failure strongly, use a filled surface color rather than colored text
- Text is a dark gray (around `#212529`), not pure black; secondary text a mid gray (around `#6B7280`)
- Never convey meaning by color alone; add an icon or words
- Color-coded states get a legend, and the legend's words must match what the colors mean
- Contrast meets WCAG AA (4.5:1 for body text, 3:1 for large text and UI parts)
- Colors are variables (tokens); screens never hold raw values

## 3. Type

- Build hierarchy with size and weight, not with boxes, bands, or colored surfaces. Make the size difference do most of the work; when everything is heavy, nothing stands out
- No extra-bold (800–900) for whole headings or blocks of text. Japanese at heavy weights packs into a dark mass
- Japanese needs more air than English: body line-height about 1.6–1.8, headings about 1.3–1.5, and slightly open tracking (about 0.02–0.04em) for body and headings. Do not carry English-tuned tight leading and negative tracking over to Japanese
- Choose typefaces per role on purpose (headings, body, numbers). Leaving the system or library default unchosen is a default and needs a written reason (§1)
- Use a fixed size scale (default: 12 / 14 / 16 / 20 / 24 / 32). No in-between values
- Bold only for headings and key values. No meaningless bold; no bold for emphasis inside sentences
- Japanese text in a gothic face (the platform's system gothic, or Noto Sans JP on the web). Large numbers, IDs, and codes in a Latin face at semibold, with slightly tightened tracking
- Units attached to large numbers (個, 件, 円, cm, etc.) at about 60% of the number's size
- When text of different sizes sits side by side (number and unit, number and description), align on the baseline, not the center
- Keep Japanese lines to 35–40 characters; split longer sentences
- Keep labels short. If explanation is needed, do not cram it into the label; add one small helper line below

## 4. Spacing and size

- Spacing in multiples of 4px (4 / 8 / 12 / 16 / 24 / 32 / 48)
- Side margins: 16px on mobile, 24px or more on wide screens. Full-width buttons keep these margins too
- 4–8px between a label and its value. Do not crowd them (a name and the label below it must not touch)
- 16–24px between blocks; 32px or more between sections
- Group by distance: related things sit close, separate topics sit far apart. Uniform gaps everywhere hide the structure
- Use the same padding for the same kind of surface everywhere (not 22 / 27 / 17 inside sibling cards)
- Tappable things are at least 44–48px tall. Text links get a tap area of the same height
- At least 8px between adjacent tappable things, and at least 16px between a button and a link. A 4px gap causes mis-taps

## 5. Surfaces, lines, icons

- One white surface (card) per group. No cards inside cards
- Shape follows importance: give the single most important item the largest surface; list the rest without boxes, separated by lines. A row of identical cards makes every item weigh the same
- No glass (translucent, blurred) surfaces and no colored or glowing shadows unless there is a reason you can state (e.g. content really sits over a photo)
- Separate with a single line or with whitespace. No decorative borders or doubled separators
- Shadows very faint, roughly a border's worth. Do not combine a shadow and a border
- Set corner radius by component size (e.g. small parts 4–8, buttons 12, cards 16). Not everything gets the same radius
- In-screen icons: one outline icon set (Tabler Icons, etc.), stroke 1.5. (App, menu bar, and favicon icons: `application-icon-design`.) Icons must not look heavier than the text
- Icons support words; never line them up as decoration. Circular icon backgrounds use a faint color
- Small status marks (priority, new, etc.) only where they carry meaning. Not everything becomes a pill

## 6. Finish

A tidy screen feels finished through how it behaves and how well it fits its platform, not through decoration. Build these into the first version instead of waiting for "make it nicer":

- **Act where the result appears.** Inputs and controls sit next to the thing they change, not in a separate form or a far corner
- **Every change is visible and reversible.** Answer at the spot that changed, leave a moment to notice it, and prefer undo over asking for confirmation
- **What the platform's users try first works.** Keyboard, right-click, text input in their language (including IME composition), system menus and integration: whatever that platform's users expect by habit
- **Each view leads with its own content.** Derived or secondary material (suggestions, leftovers, history, metadata) is visibly subordinate: below, smaller, or collapsed, never the first thing seen
- **Status in the smallest form that carries it,** next to what it describes, rather than in a banner or a separate panel
- **Appearance promises behavior.** Whatever looks interactive is; things that look alike act alike everywhere; nothing invisible (an overlay, a window drag area) blocks a control

## 7. Charts and images

Charts (for chart mechanics in depth, also use a data-visualization skill if one is available):

- Decide what is compared with what before choosing the chart. Write it down (e.g. this month vs. last month)
- Use as many colors as there are meanings. One series: one color. No rainbow bars where each bar gets its own color for no reason
- The focus series takes the accent; the comparison series is gray (a dashed line works well for "previous period")
- Axes show numbers and units (万円, 件) and the period (dates). A chart without axis values or units is decoration
- Changes always name their baseline: 「先月比 +12.5%」, never a bare 「+12.5%」

Images (home pages, LPs, store or product pages):

- Show the real thing: the store, the people, the product, the work being done. Prefer actual photos over decorative illustrations, abstract shapes, or stock-looking images
- If no photo exists yet, leave a clearly marked placeholder saying what photo belongs there, instead of filling the space with decoration
- Put the key facts next to the main image where they are seen at once (what it is, price, how to book)

## 8. States and feedback

- **Loading**: the expression is free, as long as these hold
  - The wait shows where the result will appear (not in a far corner, not as a blank screen)
  - The layout does not move when the result arrives
  - The same action cannot be repeated while waiting
  - It appears only if the wait is 0.3s or longer (flashing on fast responses is noise)
  - Options, by situation: a shimmer band or skeleton in the result's place; the current value dimmed; a progressive label on the button (`保存しています…`) with a small loader; when moving to another screen, move at once and let only the values that need the response wait in place, showing locally known values (what was entered or scanned) right away
  - A spinner on its own is the last resort. Keep shimmer subtle (small color difference, ~1.2–1.4s loop)
- **Success**: answer where the result shows, choosing the expression by situation
  - The result is visible in place (a value, row, counter, status line): change it there — the new value, the line or surface in the success color, a check icon, a short inline message
  - The action closes a unit of work (a step, batch, whole task): a larger answer is allowed — the region or whole screen takes the success state, says what was done, and offers the next step (one button, or auto-advance with a visible timer)
  - The result is not visible on this screen (background save, result lives elsewhere): a toast
  - Answer once (not in place and with a toast). Do not turn the whole screen for every small action
- **Failure**: one-phrase reason plus what to do next. If there is a correct value and an entered value, show them side by side. Never show internal error details
- **Empty**: what is missing and the one next thing you can do. If the screen does not auto-refresh, provide a refresh action. If nothing can be done, do not show guidance for actions that do not exist
- **Offline / no connection**: state clearly whether it was recorded. Assume retries must not double-record
- **Progress**: add a bar, not just numbers. Up to about 8 items, a segmented bar; more, a single continuous bar. If there is only one item, show nothing

## 9. Japanese copy

- Plain です・ます. Instructions and buttons are short and assertive
- Do not point with 「この〜」「その〜」; name the thing (not 「この棚」 but 「破損の棚」)
- Words that need a comparison target (「先に」「優先」「残り」) only when the target is on screen
- Do not drop what and how many (not 「このバッチ 3 / 5 個置きました」 but 「このバッチのオリコンを 3 / 5 個置きました」)
- Prefer the users' own words over internal system terms or English jargon. When unsure, ask the users
- Use concrete verbs. Avoid vague ones (「包む」「処理する」「対応する」); write the hand motion or the result
- Buttons say what happens (「この数で確定する」), never just 「OK」「完了」「はい」
- Back actions say where they go (not 「選び直す」 but 「用意している箱を使う」)
- State names are short business terms (not 「物を待っている」 but 「仕分け中」)
- Helper text is one line. If it does not fit, rephrase or split
- Write facts that only this screen can say, not greetings or slogans that fit any screen. Not 「おかえりなさい！今日も盛り上げましょう！」 but 「2026年11月の売上」 and 「11月1日〜28日」. State when, what, and compared with what
- Do not swap plain words for katakana English (not 「トータル売上」「オーダー数」 but 「売上」「注文数」)
- Avoid AI-sounding phrasing: 「〜しましょう」, 「ご安心ください」, 「スムーズに」, 「かんたんに」, long descriptive state names, patching everything with parentheses, strings of noun-ending sentences (体言止め)
- Call the same thing by the same word across screens

## 10. Avoid

- Gradient backgrounds, buttons, or text (including gradient-filled numbers); glowing or colored shadows; glass (translucent, blurred) cards
- Decorative badges and labels: 「PRO」「NEW」, small all-caps English section labels (「MAIN MENU」「SYMPTOMS」), upgrade banners nobody asked for. Test: if removing it changes no meaning, remove it
- Emoji
- Display or decorative typefaces for UI text; monospace for anything that is not code
- Heavy filled blocks for navigation where the platform has a lighter standard control
- Pills for everything; circular backgrounds behind every icon
- Nested cards; screens made entirely of cards
- Centering everything
- Meaningless bold or colored text
- Too many emphasized buttons
- Explanatory prose written into the screen (put explanations in annotations or docs)
- Showing the same information twice

## 11. Review after building

After building, always look at a screenshot (export from Figma, or open the page in a browser), in every theme the product supports (light and dark). Do not stop at reading the property values.

- [ ] No text overflows or gets cut off (long names, IDs, side-by-side values, labels)
- [ ] No crowded spacing (label and value, button and link, inside surfaces)
- [ ] Buttons and components keep the screen's side margins
- [ ] Numbers and units, and side-by-side text of different sizes, align on the baseline; units are smaller
- [ ] Bold, color, and icons are used only for their decided meanings
- [ ] The screen does not offer guidance for actions it cannot perform
- [ ] No 「この〜」, comparison words without a target, or vague verbs
- [ ] The same thing is not called by different words on different screens
- [ ] No missing states (loading, empty, failure, offline)
- [ ] Each principle in section 6 holds; try the actions a platform user would try first
- [ ] Nothing from section 10 appears
- [ ] Charts: colors match meanings, axes have values and units, changes name their baseline
- [ ] Headings and numbers say when, what, and compared with what; no copy that fits any screen
- [ ] Every remaining default has a written reason

Mechanical check (for code): search the source and count hits before and after fixing. Each hit is either fixed or given a reason.

- `gradient(` in backgrounds, buttons, or text (`background-clip: text`)
- `backdrop-filter`, translucent surface colors, `box-shadow` with a colored or large blurred shadow
- Emoji characters in UI strings
- `font-weight` 800 / 900, or `bold` on whole blocks
- Spacing values off the 4px scale (13, 17, 22, 27, ...) and font sizes off the type scale
- Large uniform corner radius on everything (e.g. 24px+ on every card)
- Raw color values outside the token definitions

How to review:

- When you fix something, apply the same fix to every screen that uses the same component or pattern (never fix just one place)
- When the user points something out, propose adding it as a rule to this skill or to the project's `DESIGN.md`
- Do not delete abandoned options; move them to an "Archive"
