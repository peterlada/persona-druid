# Material 3 foundations and styles: reviewer's rules

Read from the live pages on 27 December 2026.

Paths are under m3.material.io. Must, should, may, avoid and "use caution" follow the page; "don't" is a page's don't or its negative example; a plain imperative means the page gives no strength.

## Colour roles and pairings
- Should apply colours only in the intended pairs (X with on-X); other pairs can fail when contrast or theme changes. [styles/color/roles]
- Always use roles, never hex or tonal-palette values: fixed values break light/dark and contrast control. [styles/color/advanced]
- Primary = most important action or active state (FAB, high-emphasis button). Secondary = less prominent (tonal button, filter chip, selected nav icon). Tertiary = small contrasting accents (badge). Error = error states. [styles/color/roles]
- Body area `surface`, navigation area `surface container`; the mapping should stay the same at every breakpoint. [styles/color/roles]
- Text and icons on any surface: `on surface`, or `on surface variant` for lower emphasis. [styles/color/roles]
- Defaults: container-low = elevated button/card; container = top and bottom bars; container-high = FAB, basic dialog; container-highest = text field fill, switch off. May be remapped. [styles/color/roles]
- `outline` = important boundaries (text field). `outline variant` = dividers, cards, decoration. Don't use `outline` for dividers or cards; don't let `outline variant` alone define a target, unless its icon or text has 4.5:1. [styles/color/roles]
- Snackbar: inverse surface, inverse on surface, inverse primary for its action. [styles/color/roles]
- Don't give actions and plain data the same colour roles. [foundations/usability]

## Dynamic colour
- Use dynamic colour for personalisation and user-controlled contrast; static baseline gives neither. Static suits brand-led or enterprise products. [styles/color/choosing-a-scheme]
- Should ship a custom theme as fallback for people without dynamic colour. [foundations/customization]

## Custom and static colours
- Define a semantic colour (e.g. success) as a static colour with four roles: colour, on, container, on-container. [styles/color/advanced]

## Contrast
- Text: at least 4.5:1 small, 3:1 large (14pt bold / 18pt regular and up) and graphics. Disabled states are exempt. [foundations/designing]
- Clustered elements (a row of buttons): each container 3:1 against the background. A standalone FAB is exempt. [foundations/designing]
- Three levels: standard, medium (minimum 3:1), high (7:1 on essentials). Custom components get them by using roles. [styles/color/system]
- Use more than colour alone: shape, text, motion. [foundations/designing]

## Type scale
- 30 styles: 15 baseline + 15 emphasized (display, headline, title, body, label; each L/M/S). [styles/typography]
- Display = short text or numerals, best on large screens; headline = short high-emphasis text on small screens; title = medium emphasis, app bars; body = long passages; label = text inside components, captions (buttons use label large). [styles/typography]
- Roboto is the default. Expressive faces suit display/headline; use caution in titles; avoid in body. [styles/typography]
- Emphasized styles are for selection, primary actions, headlines, unread; components don't use them by default. [styles/typography]
- Sizes in sp. Line height about 1.2x for large styles, 1.5x for body and label. [styles/typography]
- Line length 40-60 characters for long text, 20-40 for short. [styles/typography]
- Use tabular figures where numbers change or align. [styles/typography]
- Links must be underlined; `primary`, or `tertiary` for less prominence. [styles/typography]

## Text resizing
- Should support at least 200% with no loss of content or function; text and line height scale, padding and gaps stay at 1x. [foundations/writing]
- Wrap first; don't cut text off with no way to see the rest. An ellipsis with no reveal is not accessible. [foundations/writing]
- At large sizes grow containers, stack side-by-side buttons, scroll one way only (vertical preferred). [foundations/writing]
- In app bar, navigation bar/rail and fixed tabs, text may stay 1x with a touch-and-hold tooltip showing it enlarged. [foundations/writing]

## Shape
- Corner scale (dp): none 0, XS 4, S 8, M 12, L 16, L-increased 20, XL 28, XL-increased 32, XXL 48, full. Generally should use only these. [styles/shape]
- Buttons are `full` by default; may be remapped. [styles/shape]
- Avoid large or full corners on information-dense containers such as cards. [styles/shape]
- Nested corners: inner radius = outer radius - padding; avoid equal radii. [styles/shape]

## Spacing and targets
- Base unit 8dp (space100); nested 2, 4, 6, 10dp. Replace hardcoded values with tokens. [styles/spacing]
- Touch targets should be at least 48x48dp even if the icon is 24dp; usually 8dp or more between them. (44 is iOS's figure; pointer targets 44dp.) [foundations/designing]

## Elevation
- Levels 0-5 = 0, 1, 3, 6, 8, 12dp. Rest only at 0-3; 4-5 are for hover and drag. [styles/elevation]
- Resting: 0 filled/tonal/outlined button, filled/outlined card, list, tabs, unscrolled app bar, navigation rail; 1 elevated card/button, modal bottom sheet; 2 scrolled app bar, navigation bar, menu, toolbar; 3 FAB, dialog, search, pickers. Avoid changing defaults. [styles/elevation]
- Show separation by tone first; shadows only to protect against a busy background or invite interaction. [styles/elevation]
- Scrim: `scrim` role at 32%, under modals and expanded navigation. [styles/elevation]

## Icons
- Material Symbols are the default: outlined, rounded or sharp. Don't mix styles or weights in a set. [styles/icons]
- 24dp standard in a 48dp target; also 20 (dense), 40, 48dp. [styles/icons]
- At 24dp, weight at least 200; regular is 400 (2dp stroke). [styles/icons]
- Navigation items must have labels. Use caution with any unlabelled icon; complex or key icons under 20dp need text. [styles/icons]

## Motion
- Springs (motion physics) replace easing/duration for components. Expressive scheme should be the usual choice; standard for utilitarian products. [styles/motion/overview]
- Spatial springs (position, size, corners) may overshoot; effects springs (colour, opacity) should not. Fast = small components, default = part-screen, slow = full-screen. [styles/motion/overview]
- Transitions still use the old pairs: emphasized 500ms on screen, decelerate 400 enter, accelerate 200 exit; standard 300/250/200. [styles/motion/easing-and-duration]

## Transitions
- Forward/back: use the platform default. On Android screens slide with a fade; the parallax slide is iOS's. [styles/motion/transitions]
- Top-level destinations: quick fade out, then in. Don't slide sideways between them. [styles/motion/transitions]
- Lateral slide, no fade: peers only (tabs, carousel); not for hierarchy. [styles/motion/transitions]
- Container transform: hero moments and shallow hierarchies; don't use in deep ones. [styles/motion/transitions]
- Enter/exit: Android components expand or collapse along an axis, away from the screen edge; uniform scaling is iOS's style. Don't use for hierarchical navigation, and don't fade a bottom sheet. [styles/motion/transitions]
- Loading: pulsing skeletons, stable layout, no content popping in. [styles/motion/transitions]
- Reduced motion on: subtle fades, no parallax or morphing. [styles/motion/transitions]
- Avoid jump cuts, slow cross-fades, bouncy springs on common transitions, many parts moving separately. [styles/motion/transitions]

## States
- State layer uses the content colour: hover 8%, focus 10%, pressed 10%, dragged 16%; one layer at a time. Layer 40dp, target 48dp. [foundations/interaction/states]
- Pressed = ripple, on all interactive components, high emphasis. [foundations/interaction/states]
- Active destination (navigation, tabs): secondary container + on secondary container; one per set. [foundations/interaction/states]
- Unavailable FAB: remove it, don't disable it. App bars, dialogs, menus, navigation, sheets and tabs have no disabled state. [foundations/interaction/states]

## Gestures and input
- Predictive back works on bottom sheet, side sheet, search bar, navigation bar and rail. [foundations/interaction/gestures]
- What a finger moves should move with it, at once. Swipe = peer views or item actions; long press = more functions or select; long press + drag = reorder. [foundations/interaction/gestures]
- With a physical keyboard: hide the virtual one; Tab order must be logical; Enter acts; Esc closes modals but keeps typed text. [foundations/interaction/inputs]
- Opening a dialog moves focus in; closing returns it to the trigger. [foundations/designing]

## Selection
- Show with check mark, checkbox, surface colour, or a mix. Navigation and tabs use an active indicator, one item only. [foundations/interaction/selection]
- Enter selection mode by long press or a shortcut (tap avatar); tap to add; exit by deselecting all or from the toolbar. [foundations/interaction/selection]

## Breakpoints and layouts
- Width (dp): compact under 600, medium 600-839, expanded 840-1199, large 1200-1599, extra-large 1600+. Design for window size, not device: phones in landscape are often expanded. [foundations/layout/breakpoints]
- Panes: compact 1; medium 1 (2 only for low density, 50/50); expanded and large 2; extra-large up to 3. [foundations/layout/breakpoints]
- Margins: compact 16dp; larger 24dp, with 24dp between panes. Fixed pane 360dp expanded, 412dp large and up. [foundations/layout/breakpoints]
- Navigation: compact = bar; medium = rail with one pane, bar with two; expanded and up = rail. [foundations/layout/breakpoints]
- Swap compact bottom sheets for menus, and full-screen dialogs for basic ones, on larger sizes. Swap only functional equivalents. [foundations/layout/breakpoints]
- On tablets and unfolded foldables limit controls in the top 25%; avoid essentials hard against the bottom edge. [foundations/layout/breakpoints]
- List-detail: two panes at expanded. Back button only in single-pane detail; selected state only in two-pane; empty detail shows a placeholder; keep scroll position. [foundations/layout/canonical-examples]
- Feed: one column of full-width cards on compact, more columns as width grows. Supporting pane: below on compact/medium, beside (360dp) on expanded. [foundations/layout/canonical-examples]
- After fold, rotate or resize, resume same state and place; keep text off the fold. [foundations/layout/layout-overview]
- Mirror layout, back/forward icons and swipes in RTL; not media controls or clocks. [foundations/layout/bidirectionality-rtl]

## Scaffold
- Bars, then rails, then panes; all content sits in 1-3 panes, at least one flexible. [foundations/layout/scaffold]
- App bar at top: title and 1-2 essential actions. Navigation bar: 3-5 primary views. [foundations/layout/scaffold]
- No primary content in the safety region (status and gesture bars). [foundations/layout/scaffold]
- Toolbars, chat inputs and FABs float in the rail region above the navigation bar. [foundations/layout/scaffold]

## Writing and UI text
- Sentence case everywhere, including titles, buttons, menus and navigation; no all-caps. [foundations/content-design/style-guide]
- State the consequence and how to undo it, neutrally. [foundations/content-design/style-guide]
- "You/your", not mixed with "me/my"; caution with "we". [foundations/content-design/style-guide]
- No full stop on single-sentence labels, tooltips or dialog text; use contractions. No ellipsis on buttons or menu items; few exclamation marks. [foundations/content-design/style-guide]
- Short sentences, no idioms; avoid "please" and "sorry" in errors; translations average 1.5x longer than English. [foundations/content-design/global-writing]
- Notifications: title under 29 characters, collapsed body under 40, expanded under 80, 1-2 buttons of 1-2 words. Don't repeat the app name or say "today/tomorrow"; offer an opt-out. [foundations/content-design/notifications]

## Alt text and labels
- Label icon-only buttons by purpose, not looks ("Voice search"); leave out the role ("button"). [foundations/designing]
- Hide decorative images from screen readers. [foundations/designing]
- Alt text up to 140 characters (another page says 125); no "image of"; don't repeat the caption. [foundations/content-design/alt-text] [foundations/writing]
- Prefer standard platform components: they carry accessibility support. [foundations/designing]

## Usability and hierarchy
- One primary task per screen; its action is the largest element, in primary, within easy reach (low on a phone). [foundations/usability]
- Group settings and related items in subtle containers with headings. [foundations/usability]

## M3 Expressive
- Tactics: size, shape, colour, containment, emphasized type, spring motion. Don't use too many at once. [foundations/usability]

## New, renamed, deprecated
- Aug 2026: line height by language script. [styles/typography]
- May 2026: scaffold and spacing system; "window size classes" are now "breakpoints". [foundations/layout/layout-overview]
- May 2025: springs [styles/motion/overview]; 35 shapes and 20/32/48dp corners [styles/shape]; emphasized type [styles/typography]; three contrast levels [styles/color/system].
- Feb 2023: tone-based surface roles replaced +1 to +5 elevation surfaces [styles/color/system]; surface tint is deprecated [styles/elevation].
- Old easing/duration is no longer maintained, except that transitions still use it. [styles/motion/easing-and-duration]
- "Custom colours" are now "static colours". [styles/color/advanced] Material Icons are legacy. [styles/icons]

## Gaps
- Interactive token tables are missing from the text: sp sizes, weights and tracking of the type styles, baseline hex values, spring damping and stiffness, and most spacing token names. Don't cite those pages for them.
- The medium-breakpoint table omits the collapsed rail that the page's text recommends; the text is followed here.
