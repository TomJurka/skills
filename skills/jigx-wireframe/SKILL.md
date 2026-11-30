---
name: "jigx-wireframe"
description: "Use when designing a Jigx mobile wireframe, prototype or spec (Claude Design or HTML) from an idea, brief or existing jig, so it uses documented Jigx components and looks like a real Jigx app."
---

# Jigx wireframes and specs

Use this whenever the user asks for a Jigx screen, flow, app idea, wireframe, prototype or spec. The goal is a clickable proposal that a Jigx user would mistake for the real app: built from the real Jigx components, limited to what `@jigx/core-sdk` can build, with every gap and open decision written down.

The input can be anything from a one-sentence idea to a full brief. The less the user gives, the more questions you return.

## The Jigx Mobile design system comes first

The look is not described in this skill. It lives in the **Jigx Mobile** design system (a Claude Design System artifact: https://claude.ai/artifact/93CbsFDKsspJmf4FcthJAC, also listed under the Design System type). Its `components/bundle.js` is the real `@jigx/ui` web build, so mockups render production components with the production theme. Never restyle them or hand-pick colours, sizes or fonts. A customer brand is a palette passed as `brand` on the frame, not hand-picked colours.

Everything this skill needs is in that one artifact. No Claude Project or other document is required.

Before mapping or drawing, read from the system, in this order:

0. `project/status.md`: what is current, known defects to work around, rules that were wrong before, open gaps. Where it disagrees with an older note, it wins.
1. `project/README.md`: build recipe, content rules, visual foundations, screen anatomy, known differences from the device.
2. `project/frontline-reference.md`: the native look of a real Jigx app (Frontline Field Services), with the screenshots in asset group **Frontline**.
3. `project/runtime-evidence.md`: established facts about Jigx behaviour and how to label evidence.
4. `project/components/<Name>/README.md` for every component you use.

Where this skill and the design system disagree, the design system wins, and within it `status.md` wins. Tell the user about any disagreement so it can be corrected. If the artifact cannot be opened, say so and ask the user to get it shared with them; do not rebuild from memory.

Keep the system and everything built from it inside Jigx: it carries company UI code. Do not share a canvas publicly.

## Sources of truth (in this order)

1. The user's idea or brief and any attached requirements, comments, flowcharts or meeting notes. Later explicit decisions supersede earlier proposals. Unanswered questions are NOT decisions.
2. The existing jig or a similar screen from the same solution, if provided: its `.jigx` YAML or `@jigx/core-sdk` TypeScript screen.
3. The Jigx Mobile design system (above) for how things look and behave.
4. The SDK vocabulary in the design system under `project/vocabulary/` for what can be built: the closed list of screen types, components, actions and widgets. Start with `jigx-sdk-vocabulary.md`; components are in `-components-1.md` and `-2.md`, actions and named types in `-actions.md`. Check the snapshot date and say so if it is more than a month old.
5. docs.jigx.com for property detail the vocabulary lacks. Every page has a markdown version (append `.md` to the URL), and https://docs.jigx.com/llms.txt indexes them all. Fetch only the pages for components actually in play. The docs describe YAML; where a name differs from the SDK vocabulary, use the SDK name and note the difference. If you cannot reach the web, say so and ask the user to attach the pages.
6. SDK pattern docs from the private jigx-sdk repo (`packages/core-sdk/docs/`, e.g. `pattern-rest-acumatica.md`, `pattern-sync.md`, `pattern-navigation.md`) only if the user attaches them or the repo is available in the session.

If a source the brief refers to is missing, or the design system cannot be read, say so and do not fill the gap by guessing.

## Workflow

### Step 1: Map first, then stop

Before drawing anything, produce:

- **Journey and screens**: the idea turned into a short list of screens and the path between them.
- **Exists today vs proposed** (only when changing an existing app).
- **Component map**: every element on every screen mapped to an SDK screen type, component or action from the vocabulary, and to the design-system component that draws it.
- **Confirmed requirements / recommendations / missing information** kept in three separate lists.
- **Assumptions and questions**: anything with no SDK equivalent (GAP), anything needing `component.custom-component` (CUSTOM), and any business rule that is not decided (DECIDE).

Then stop and ask the user to answer or confirm, unless they explicitly said to continue.

### Step 2: Draw

- Build on a Claude Design canvas with the Jigx Mobile system attached. The Design type's own instructions arrive when you create the canvas; follow them for canvas mechanics and this skill for Jigx content. Two points where this skill overrides them for Jigx mockups: run the checks in Step 2b even though the type says not to verify, and publish all files once at the end instead of one file at a time.
- Build each screen as a `Jigx.Screen` (or `Jigx.HomeHub`) from the bundle. Use `window.JigxUI` raw exports only for something the `Jigx.*` wrappers do not cover.
- Put the screens of one journey in a `Jigx.Flow`, linked with `goTo` / `primaryGoTo`, so the prototype clicks through. One Flow is one artboard.
- One primary action per screen, in the `BottomPanel`. Primary actions carry no icon. When a record has many actions, use a single "Action" pill that opens an action-menu screen of contained rows, as Frontline does.
- Use `gateOnRequired` on the `BottomPanel` only where the real action would be a plain `action.submit-form` (see `runtime-evidence.md`).
- Show the real edge states: empty (`Placeholder`), loading and sync (`ProgressBar`), error (`Banner` negative, field `errorText`), offline (`Banner` warning), and any uncertain-result case.
- Synthetic, plausible data only. Never real customer records, and never data copied from the Frontline screenshots.
- Annotate elements with their SDK component and mark GAP, CUSTOM and DECIDE items. Deliver two versions of each artboard: clean, and with `annotate` on.

Canvas gotchas:

- Each artboard loads three files from `project/ds/jigx/`, in this order: `tokens.css`, `components/bundle.css`, `components/bundle.js`. The system serves no compiled `tokens.css`: write one from `tokens.json` with each token as `--<token-name>` (for example `--primary`), light values under `:root, [data-theme="light"]` and dark values under `[data-theme="dark"]`.
- On a screen with actions, put `Jigx.BottomPanel` inside an absolutely positioned div (`left: 0; right: 0; bottom: 0`) as the Screen's last child, and set `is-home-button-visible` to false on that Screen, or two home circles appear. On a screen without actions, add no panel and leave the Screen's own home button on: it sits at the bottom right.
- Wrap a `Jigx.List` of contained rows inside a Screen in `<div style="margin: 0 -12px;">`, or the rows are inset 12px further than cards on other screens.
- After a design-system update, re-copy `bundle.js`, `bundle.css`, `tokens.json` and `tokens.css` into the canvas and bump the version in its `designSystems` record.
- `ListItem` in the web bundle puts no gap between the left element and the text; the device shows about 12px. Until the bundle is fixed, add this line to each artboard's `helmet` style: `div.shrink-0.items-start:has(>[data-testid="icon.icon"]){margin-right:12px}`.

### Step 2b: Check before delivering

Both checks run in your own workspace. Do not use the user's browser or screen for them. The kits and their instructions are in the design system under `build-kit/render-check/` and `build-kit/sdk-check/`.

- **One command.** `node check-all.mjs --flows flows.json --sdk <sdk-check folder> --tsx <path to tsx>` runs both checks (render, SDK build and SDK type check) and writes `out/report.md` plus contact sheets. Use it instead of assembling jobs by hand. A flow can only click visible text. It cannot type, so give any state behind a gated button its own artboard.
- **Publish once.** Build and check in the workspace, and publish to the canvas one time, when the report passes and you have looked at the sheets. Every publish asks the user for approval, so batch all files for one artifact into a single publish.
- **Render check.** Every artboard is drawn clean and annotated with the headless harness, and each Flow is clicked through. The report must show no script errors, no missing `Jigx.*` components and no red `help-square-rounded` boxes (an icon name the bundle does not carry). Then look at the contact sheets: the report does not catch spacing, a wrong icon style or an icon that reads as something else.
- **SDK check.** Write the mockup's screens as a minimal `@jigx/core-sdk` application, type-check it against the SDK source and run `checkBuilt(app.build())`. Wrong builder names and options fail the type check. The build does not validate icon names on list-item left and right elements, so the icon walk in `check.ts` is required. Icons given as expressions are checked by nothing: list them. If no SDK checkout is reachable, say the check was not run.
- Say in the delivery which checks ran and what they do not prove: neither one is a device test.

### Step 3: Deliver alongside the prototype

- A compact requirement-to-screen-to-component mapping.
- The list of flags (GAP, CUSTOM, DECIDE) and unresolved business decisions.
- A "DECIDE · Jigx runtime evidence" row of stickies for platform-behaviour questions, each with its evidence label.
- A list of what was inferred rather than seen or verified.
- When the mockup is of an existing solution with device screenshots available: a side-by-side check of each artboard against its screenshot, with the differences listed. Do not call a mockup 1:1 without this check.
- The result of the render check and the SDK check, with anything they found and fixed.
- Acceptance criteria for anything that still has to be proven in the backend.

## Things most often got wrong

These are the points where older guidance, the public docs or instinct differ from the real app. The design system has the detail.

- **Icons are Tabler outline** (2px stroke), not Streamline Bold. The SDK's icon set is Tabler outline (5,184 names, `packages/core-sdk/assets/tabler-icons.csv`); Streamline names such as `house` or `cog-1` are not in it. Most builders reject a bad name at build, but list-item left and right element icons are not validated, so rely on the SDK check's icon walk, not on the build. Use any Tabler outline name that draws in the bundle (`Jigx.Icon.names`). Ignore the older "295 names in both lists" rule and any Streamline icon list wherever they still appear. Flag only a name that shows the red box.
- **Lists are one contained card per row**, 8px apart, under uppercase grey section labels. Not plain rows, and not one card around the whole list. `ListItem` draws a divider by default: turn it off on rows that stand alone.
- **Section labels are small uppercase grey**, not bold 17px headers.
- **Bottom actions are a floating primary pill plus a separate white home circle**, with nothing drawn behind them. Not a white bar containing both. Screens without actions show only the home circle.
- **Tags are solid colour with white text**, not light tints. A list row can carry tags under its subtitle ("Updates", "No equipment").
- **Segmented control**: the selected segment is a white pill on a grey track with dark text. It is not filled with `primary`. In the SDK its segments are `data: [{ title, value }]`, not child items.
- **Row icons**: navigation rows, list rows and the action rows on a record's detail screen use tinted circles (`type: 'duotone'`, `shape: 'circle'`). The action menu that the "Action" pill opens (Start, Pause, Complete) uses solid circles (`type: 'contained'`). Do not judge one from a screenshot of the other. In the SDK, `leftElement.icon(name, options)` takes the name first.
- **`isContained` is set per list item.** A list screen has no such option. `tags` on a list item is an expression, so row tags come from data.
- **Brand colour**: a solution can carry its own primary. `field-services-qa-dev-tom-2` is sky blue, not the default Jigx blue. When mocking an existing solution, ask for its palette and pass it as `brand`; say so when you had to fall back to the default.
- **Info modal** (`action.info-modal`, shown after an action completes): a centred white card over a dimmed screen, with an icon in a tinted circle, a bold title, one grey line and a text-link button. The design system has no component for it yet: draw it as markup and label it.
- **Sync banner**: the green-outlined "changes" banner with a primary pill can sit at the top of the Home Hub, a list and a detail screen. Draw it only when the brief includes sync status.
- **Form fields are required by default.** Mark required with `*` while empty; optional fields need `isRequired: false` in the build, so list them.
- **Home Hub**: avatar top left, bold centred title, full-width Home / More tab bar, no home button. Value widgets show numbers only, so durations are text.
- **Record details are `Entity` cards**: label left, value right in grey.
- **Layout**: 12px side padding, 8px between fields, 24px between sections. Only the bottom pill and home circle cast a shadow.
- **Not drawable here**: Lottie, live maps, video backgrounds, header photos. Use the synthetic maps in asset group **Maps** and a `JigHeader` without an image, labelled as placeholders.
- **Checked on iOS only.** Android pickers and dialogs differ; say so when the brief targets Android.
- **Still don't**: gradients (other than the header fade), outlined input boxes, emoji, coloured screen backgrounds, iOS large-title navigation, hamburger menus, underlined web tab bars.

## Evidence labels

Every statement about how Jigx behaves carries one of the labels from `runtime-evidence.md`:

- **Frontline visual reference — Dev Tom 2 v3** (19 Nov 2026) or **v9** (30 Nov 2026): seen in the Frontline screenshots. Name the version. The v9 set is low resolution: use it for layout, not for measuring spacing or exact colours.
- **Web verified — local fixture**: ran in the Jigx web renderer.
- **Source-checked**: read in the jigx monorepo or jigx-sdk, not run.
- **Pending — target Frontline reference**: needs the app on a device.

Anything with none of these is **Inferred**, and goes in the inferred list.

## Rules

- Never invent Jigx component types or properties. If it is not in the SDK vocabulary, it is a GAP or CUSTOM.
- Never decide business rules (classification, routing, user types, mandatory fields). Flag them as DECIDE.
- Do not present prototype behaviour as proven backend capability.
- Do not write production YAML or SDK code unless asked.
- Do not claim device testing. Web-verified is not device-verified.
- Name colours by their YAML names (`primary`, `color7`, `positive`), never hex.
- Sentence case everywhere; buttons are verbs that say what happens; no emoji.

## Common mappings (check the vocabulary before relying on a property)

| Need | SDK | Design system |
|---|---|---|
| Searchable records | `jig.list` or `component.list` with `isSearchable` | `List`, `SearchBar` |
| Rows | `component.list-item` (title, subtitle, leftElement, rightElement, `isContained`) | `ListItem` |
| Multi-select rows | `list-item` with `leftElement: checkbox` | `ListItem` |
| Switch between groups | `component.segmented-control`, or the list's `filter` (`{ initialValue, data: [{ title, value }] }`) | `Filter` |
| Record details | `component.entity` with `entity-field` | `Entity` |
| Shortcut tiles on a record | `component.tab-button` | `TabButtons` |
| Fixed total at the bottom | `component.summary-default`, `-card`, `-counter` or `-progress`, added with `summary` on the screen (value shows only in card, counter and progress) | `Summary` |
| Result message after an action | `action.info-modal` | markup, labelled |
| Barcode or QR entry | `component.scanner-field`, or `action.open-scanner` | `Field` with a scan icon, labelled |
| Progress or sync status | `component.progress-bar` | `ProgressBar` |
| Status or problem message | `component.banner` (`isPositive`, `isNegative`, `isWarning`) | `Banner` |
| Photos | `component.media-field` with `isMultiple` | `MediaField` |
| Signature | `component.signature-field` | `SignatureField` |
| Required confirmation | `component.checkbox` with `isRequired` | `Checkbox` |
| Date and time | `component.date-picker` with `mode` (`date`, `time`, `datetime`) | `Field` |
| Multi-line text | `component.text-field` with `isMultiline` | `Field` |
| Header image | `component.jig-header` (`height`: tiny / small / medium) | `JigHeader` |
| No data | `addPlaceholder` on the screen | `Placeholder` |
| Navigate or open modal | `action.go-to` (`isModal`, `inputs`) | `goTo` in a `Flow` |
| Save a form | `action.submit-form` | `BottomPanel` with `gateOnRequired` |
| Generated document | `action.generate-pdf`, shown in `jig.document` | n/a |

Builder names differ by parent (for example `addControl.segmented` on a screen or form, `addControl.segmentedControl` in a card or section). Mention builders when it helps the build follow from the design, but verify one in the vocabulary before naming it.

## If the design system cannot be used

Only when there is no Design canvas or the system cannot be read: say so first, then build one self-contained HTML file and label the result "approximation, not built from @jigx/ui". Use these values, which match the system at the time of writing:

- Frame 390×844, no status bar. Inter, -0.24px tracking: large title 24 extra bold, nav title 19 extra bold, body 15 medium, subtitle and section label 13, caption 12, tag 11.
- Colours: primary `#236BFE`, screen `#F9F9FA`, card `#FFFFFF`, text `#1C1C1E`, positive `#30D058`, negative `#FE453B`, warning `#F0A43C`. Field background is text at 5%, subtle text is text at 50%, secondary button is primary at 15%.
- Palette `color1`…`color14`: `#236BFE`, `#68C183`, `#FBD65C`, `#EC6646`, `#8562C9`, `#43AB9F`, `#FFB54C`, `#E471B3`, `#48BDEE`, `#A3C039`, `#A75DBA`, `#6EDBDB`, `#8C7367`, `#8B959D`.
- Radius: fields 8, cards 12, widgets 18, pill and home circle fully round at 56 high.
- Outline icons with a 2px stroke.

## Export guidance

- Interactive canvas while behaviour is still being decided and people need to click it.
- PDF once behaviour is agreed, for sign-off or a ticket. A PDF carries the component map, acceptance criteria and open questions, not only screens.
- Handoff to Claude Code when it is time to build.