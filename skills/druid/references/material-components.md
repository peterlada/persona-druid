# Material 3 components: rulebook for reviewing native Android apps

Read from the live pages on 27 December 2026.

MUST = the page says must, required or never. SHOULD = should, recommended, or a do/don't caption. MAY = allowed. No mark = spec or fact. "(inference)" = not on the page. Paths are under m3.material.io.

## All buttons: choosing emphasis
- SHOULD: one prominent high-emphasis button per screen; the rest visibly quieter. [components/all-buttons]
- High: FAB family, filled, split button, standard group. Medium: tonal, elevated, outlined (good for "back out"). Low: connected group, text, icon button. [components/all-buttons]

## Buttons
- Five colour styles, sizes XS-XL, round or square. May 2025 added sizes, toggles and shape morph. [components/buttons]
- Small (default) is 40dp high with a 20dp icon; side padding SHOULD be 16dp, no longer 24dp. [components/buttons]
- MUST: XS and S have a 48x48dp target. [components/buttons]
- Container/label: filled primary/on primary; tonal secondary container/on secondary container; elevated surface container low/primary; outlined outline variant/on surface variant; text primary. Others MAY be used at 3:1. [components/buttons]
- SHOULD: filled for the final or most important action, ideally once per page. [components/buttons]
- SHOULD: outlined and text sit on plain backgrounds, not images; keep outlined away from chips. [components/buttons]
- SHOULD: label is 1-3 words, sentence case, one line, never truncated; at 200% text on Android it fits two lines. [components/buttons]
- SHOULD: one leading icon at most, beside the label, not above it. [components/buttons]
- SHOULD: cap button width in large windows; no long, flat, near-empty buttons. [components/buttons]
- SHOULD: toggles only for binary choices; outlined icon off, filled icon on; labels of similar length. [components/buttons]
- 3:1 contrast with the background (container, or label for outlined/text). Accessibility label matches the visible one. [components/buttons]

## Button groups (new, May 2025)
- Standard: related actions; a press briefly changes neighbours' width. Connected: choose options, switch views, sort. [components/button-groups]
- SHOULD: use the connected group in place of the segmented button. [components/button-groups]
- SHOULD: connected groups hold toggle buttons (single- or multi-select); avoid them when nothing can be toggled. [components/button-groups]
- SHOULD: one colour style per connected group; no text or standard icon buttons in any group. [components/button-groups]
- SHOULD: same size and shape within a standard group; mix sizes only for hero moments. [components/button-groups]
- Standard gaps: XS 18, S 12, M/L/XL 8dp. Connected gap: 2dp at every size. [components/button-groups]
- SHOULD: one line, never wrapped; narrow the buttons or move trailing ones to overflow. [components/button-groups]
- SHOULD: connected group fills its container, capped in larger windows; standard group hugs its buttons. [components/button-groups]
- SHOULD: 48x48dp minimum target per button. Label each button, not the container; expose selected state. [components/button-groups]

## Segmented buttons (no longer recommended, May 2025)
- Replacement: connected button group, mostly the same function. [components/segmented-buttons]
- If still used: 2-5 segments; more or complex choices SHOULD be chips. [components/segmented-buttons]
- Selection shows by checkmark and colour, not colour alone. Single-select acts as a radio group, multi-select as checkboxes. [components/segmented-buttons]

## Icon buttons
- For common, understood actions, a few at a time. MUST be a system icon whose meaning is clear. [components/icon-buttons]
- XS 32, S 40 (default), M 56, L 96, XL 136dp; three widths. Sizes, widths and morphing date from May 2025. [components/icon-buttons]
- MUST: 48x48dp target for XS/S, also when nested. [components/icon-buttons]
- Emphasis: filled, tonal, outlined, standard. SHOULD: filled is rare; equal actions get equal size. Icon contrast 3:1. [components/icon-buttons]
- SHOULD: toggles go from outlined to filled icon (or heavier weight), so selection is not colour alone. [components/icon-buttons]
- Label states the action ("Add to favorites"), not the icon's name. [components/icon-buttons]

## Split button (new, May 2025)
- One main action plus a menu of related ones. Each half needs a 48x48dp target; the trailing half announces expanded/collapsed. [components/split-button]

## Toolbars (docked replaces the bottom app bar)
- Actions for the current page. Docked: actions common to several pages. Floating: actions for this page's content. [components/toolbars]
- SHOULD NOT: show a toolbar with a navigation bar. Navigation bar on top-level pages, toolbar on pages beneath. [components/toolbars]
- 64dp high by default, 16dp minimum end padding, 48x48dp targets. [components/toolbars]
- Docked: bottom only, full width, square corners. Floating: 16dp from the edge (24dp if vertical), fully on screen. [components/toolbars]
- SHOULD: in compact, one horizontal toolbar with extras in overflow; beside a rail, a vertical one on the opposite side. [components/toolbars]

## App bars
- Search, small, medium flexible, large flexible. Baseline medium and large are no longer recommended (May 2025): use the flexible ones. [components/app-bars]
- SHOULD: describe the page; one action, two at most; more go to a toolbar. Avoid an overflow menu where possible. [components/app-bars]
- SHOULD: at most one filled or tonal icon button, then no second icon. [components/app-bars]
- SHOULD: never truncate the headline; small bars don't wrap; flexible bars wrap to two lines. [components/app-bars]
- Colour: surface at rest, surface container on scroll; no shadow. [components/app-bars]
- Search app bar: home pages where search is key; hint includes "Search"; two trailing icons at most on phones, plus an avatar. [components/app-bars]

## Cards
- Content and actions about one subject. SHOULD NOT card everything: prefer spacing, headlines or dividers when simpler. [components/cards]
- Filled, elevated and outlined differ in style only. Roles: surface container highest; surface container low at level 1; surface with outline variant. [components/cards]
- Radius 12dp, side padding 16dp, at most 8dp between cards. [components/cards]
- SHOULD: a card is either tappable as a whole with no buttons or links inside, or an inert container holding actions. Never place an action on an actionable surface. [components/cards]
- The same page also shows cards with a "primary action area" beside other controls: treat as separate regions of an inert card (inference). [components/cards]
- Tappable card: ripple, one focus stop, button or link role. Inert card: no ripple, no role, each action focusable. [components/cards]
- SHOULD: no scrolling inside a card on mobile; expand it. [components/cards]
- SHOULD: one swipe action per card, no swipeable content inside; drag and swipe need a single-tap alternative. [components/cards]

## Lists
- Expressive list (December 2025) recommended for new designs; baseline still supported. Standard or segmented (gaps). [components/lists]
- Single-action and select rows SHOULD have no nested actions. [components/lists]
- Multi-action rows: main action fills leading and content area; two or three secondary actions trail. Unlike cards, this allows extra buttons on a tappable row. [components/lists]
- A trailing icon only shows status; use an icon button for an action. [components/lists]
- Radio for single-select, checkbox or switch for multi-select; one selection control per row. [components/lists]
- Selected rows get 16dp corners and SHOULD show a second cue beyond colour. [components/lists]
- Baseline heights 56, 72, 88dp; 88dp or three lines aligns to top. Targets 48dp. [components/lists]
- SHOULD: elements in the same place in every row; visuals at the leading edge; supporting text 1-3 lines. [components/lists]
- Swipe actions (Android Views only) need a visible alternative. In Compose the radio or checkbox role is on the whole row. [components/lists]

## Switch
- For settings and standalone on/off options; takes effect at once, no Save. [components/switch]
- SHOULD NOT: pick between two opposing options (list/map): use a connected button group. Not a button or checkbox-list substitute. [components/switch]
- Track 52x32dp, target 48dp. On: primary/on primary. Off: surface container highest/outline. [components/switch]
- SHOULD: inline label saying what "on" does; no text inside the switch; clear handle icons (check, X). [components/switch]

## Radio button
- One choice from a visible set of five or fewer; use a menu if space is tight. [components/radio-button]
- SHOULD: stack vertically; avoid horizontal rows. Don't nest. [components/radio-button]
- SHOULD: one option preselected (though the accessibility text allows none at first); add "None" if opting out is valid. [components/radio-button]
- Icon 20dp, target 48dp; selected primary. Tapping the label also selects. [components/radio-button]

## Checkbox
- Several related options, or a parent with children (indeterminate when some are checked), rather than switches. Target 48dp; label tappable. [components/checkbox]

## Chips
- Secondary choices, filtering, entered items; primary or start/finish actions are buttons. [components/chips]
- Expressive (August 2026): filter and input chips restyled (12dp corners, round when selected). Assist and suggestion chips no longer recommended: use XS buttons. [components/chips]
- Filter chips: noun labels, a set not a lone chip; all sets on a page single-select or all multi-select. [components/chips]
- Baseline height 32dp; 8dp gap; MUST: 48x48dp per action; two-action chips at least 88dp wide. [components/chips]
- MUST: a cue that chips are interactive: group label, context, outline role at 3:1, or an icon. [components/chips]

## Dialogs
- Critical information or a decision that blocks the app; use sparingly. Low or medium priority SHOULD be a snackbar. [components/dialogs]
- Basic: 280-560dp wide, 28dp corners, 24dp padding, surface container high, scrim. [components/dialogs]
- SHOULD: headline is a specific question or statement; no "Are you sure?", "Warning!" or apology. [components/dialogs]
- SHOULD: two actions at most, text buttons at the trailing edge, confirm outermost (on top if stacked). One only to acknowledge. No "Learn more". [components/dialogs]
- SHOULD: in a basic dialog, disable confirm until a needed choice is made; never disable dismiss. [components/dialogs]
- Full-screen: compact only; forms, unsaved changes. Close X, verb action (Save, Create) kept enabled, discard prompt on dismiss. [components/dialogs]
- SHOULD: title and buttons stay pinned on scroll. Alerts close only by an action; others also by scrim or Back. [components/dialogs]
- Focus goes to the first interactive element; the label is the headline; headline fits four lines at 200% text. [components/dialogs]

## Bottom sheets
- Secondary content, compact and medium. Standard sits alongside the page; modal blocks it. MAY become a side sheet when expanded. [components/bottom-sheets]
- Modal: an alternative to menus or simple dialogs for long lists or items with descriptions. [components/bottom-sheets]
- 28dp top corners, surface container low, max width 640dp, top margin 72dp. [components/bottom-sheets]
- SHOULD: a modal opens at no more than half the screen height, then expands and scrolls. [components/bottom-sheets]
- Dismiss by scrim, swipe down, an item or Back (with predictive back). SHOULD: full-screen modals show a close control. [components/bottom-sheets]
- MUST: resizable sheets offer a non-drag way (tapping the 48dp handle, or a button). Handle has a label and button role. [components/bottom-sheets]

## Snackbar
- Brief, low-priority news about a process; one at a time; never steals focus. [components/snackbar]
- SHOULD: one action at most, as a coloured text button (Undo); Dismiss is unnecessary by default. [components/snackbar]
- SHOULD: with an action, stay until acted on or dismissed; without, leave after 4-10 seconds. [components/snackbar]
- SHOULD: at the bottom, above the FAB, not over navigation; no icons, links or filled button; two lines at most on phones. [components/snackbar]
- SHOULD NOT: be the only route to a core action. Announce by polite live region. [components/snackbar]

## Navigation bar
- 3-5 top-level destinations, compact and medium; same on every screen. Fewer than three: tabs. More than five: modal rail or tabs. [components/navigation-bar]
- Flexible bar (May 2025, shorter) replaces the baseline bar; vertical items in compact, horizontal in medium. [components/navigation-bar]
- SHOULD: every item labelled, 1-2 words, no truncating or shrinking; wrapping only when text is enlarged, fully visible to 200%. [components/navigation-bar]
- Surface container; active: filled icon on a secondary container pill, label secondary; one active item only. Icons 3:1. [components/navigation-bar]
- SHOULD: re-tapping the active item scrolls to top; no swiping between destinations. [components/navigation-bar]
- SHOULD NOT: be covered by a FAB, or hide on scroll while a screen reader runs. [components/navigation-bar]

## Navigation rail
- Medium and larger windows; 3-7 destinations; never with a navigation bar. In compact, only as a modal opened from a menu icon. [components/navigation-rail]
- Collapsed rail replaces the baseline rail, expanded rail replaces the drawer (May 2025). [components/navigation-rail]
- SHOULD: leading edge, same place on all screens; items centred on tablets; menu and FAB at the top; labels not truncated. [components/navigation-rail]

## Navigation drawer (no longer recommended, May 2025)
- Replacement: expanded navigation rail, standard or modal. [components/navigation-drawer]

## Tabs
- Sibling groups of related content, not sequential steps; tabs sit within a page, navigation bars between pages. [components/tabs]
- Primary: under the app bar. Secondary: a second level inside content, below primary. [components/tabs]
- SHOULD: full-width row; four fixed tabs at most in compact, otherwise scrollable with the first tab inset 52dp. [components/tabs]

## Search
- Search bar for one view, search app bar for global search, icon button when secondary. [components/search]
- Contained style replaces divided (February 2025). [components/search]
- Bar 56dp high, 360-720dp wide; side margins 24dp, 12dp when focused; surface container high. [components/search]
- SHOULD: results full-screen in compact, docked in larger windows; Back restores the original state. [components/search]
- MUST: announce when suggestions or results appear. Label equals the hint; role is text field. [components/search]

## Progress and loading indicators
- Under 200ms show nothing; 200ms-5s a loading indicator; over 5s a progress indicator. [components/progress-indicators]
- Loading indicator (new, May 2025, 48dp) replaces most indeterminate circular spinners. SHOULD NOT turn into a determinate one. [components/loading-indicator]
- Pull-to-refresh SHOULD have a non-gesture alternative such as a menu item. [components/loading-indicator]
- SHOULD: one indicator for a group; one variant per process everywhere; linear on an edge, circular centred. [components/progress-indicators]
- MUST: determinate progress is accurate. Track 4dp by default; wavy shape optional (August 2024). [components/progress-indicators]
- Progress bar role, with a label naming what is loading. [components/progress-indicators]

## Badges
- Unread or count on navigation items, app bar icons and tabs. Small 6dp dot; large 16dp, four characters at most including "+". [components/badges]
- SHOULD: error/on error colours, upper trailing corner of the icon, hidden once visited, never cut off. [components/badges]

## Divider
- SHOULD: only where space can't group items; separates groups, not each item. [components/divider]
- 1dp, outline variant. Full width between unrelated sections; inset (16dp) between related content. Decorative: no contrast minimum. [components/divider]

## Tooltips
- Plain: names an icon-only control; needless beside a visible label. Rich: explanation, up to two text buttons. [components/tooltips]
- SHOULD NOT: hold critical information (use a dialog) or cover their element; one at a time. On touch, long press shows them. [components/tooltips]

## Menus
- Temporary actions; always-visible ones belong in a toolbar. Vertical menus (November 2025) recommended for new designs. [components/menus]
- SHOULD: consider a bottom sheet in compact; menus suit larger windows. [components/menus]
- Selection shows by shape, colour and ideally a check. No switches or buttons inside items; 48x48dp targets. [components/menus]

## Sliders
- MUST: apply immediately. Standard, centered or range. [components/sliders]

## Text fields
- Expressive update (June 2026): 16dp corners, no active indicator, label on surface variant; baseline remains supported. [components/text-fields]
- SHOULD: filled by default, outlined if contrast is poor; never both on a page. [components/text-fields]
- SHOULD: label always visible, one line; error text replaces supporting text, says how to fix it, and comes with an icon. [components/text-fields]
- MUST: mark required fields. 20dp between fields; full width only in compact. [components/text-fields]
- Label and input text 4.5:1, icons 3:1. Errors use an alert role; icon buttons are labelled by action. [components/text-fields]

## Floating action button
- The screen's most important constructive action (create, share, start); one per screen, and many screens need none. [components/floating-action-button]
- SHOULD NOT: use for minor, unclear or destructive actions; put in a card; badge it. [components/floating-action-button]
- Medium is the size recommended for most cases. Small FAB and surface colours no longer recommended (May 2025). [components/floating-action-button]
- SHOULD: lower trailing corner in compact and medium; upper leading, or in the rail, when expanded. [components/floating-action-button]
- SHOULD: if the action is unavailable, hide it, don't disable it. Label describes the action. [components/floating-action-button]

## Skimmed components
- Extended FAB: when the icon alone is unclear; label 1-2 words; 56, 80, 96dp; not one of a set of options. [components/extended-fab]
- FAB menu: 2-6 related actions, opened only from a FAB; replaces stacked small FABs; not with a toolbar or rail. [components/fab-menu]
- Carousel: visual items with little text; 8dp gaps, 28dp corners; use cards when text matters. [components/carousel]
- Date picker: no calendar modal for distant dates such as birthdays. [components/date-pickers]
- Time picker: MUST offer a switch to typed input; follow the 12/24-hour setting. Scroll variant added October 2026. [components/time-pickers]
- Side sheet: optional content on the trailing edge, 400dp at most; modal in compact. [components/side-sheets]
- Scroll field: short numeric ranges; inactive values 48dp high. [components/scroll-fields]

## Choosing for a row of mutually exclusive answers
- Persisting choice with a selected state: connected button group, single-select. [components/button-groups]
- One-shot answers that act on tap and leave nothing selected: standard button group of default buttons, equal size and style, one line (inference from the toggle rule). [components/button-groups]
- Quick replies were suggestion chips; Expressive makes them XS buttons. [components/chips]

## Gaps
- Sizes that exist only in diagrams or token tables: app bars, navigation bar and rail, FAB, buttons other than Small, expressive lists and menus. Take them from tokens.
- Pages disagree: FAB "nested within" the navigation bar versus above it; button label on one line versus two at 200% text; radio preselected or not.
- The checkbox page's keyboard table describes chips. The seven components under "Skimmed" were not read in full.
