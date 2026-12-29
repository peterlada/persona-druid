# Android design and quality rulebook

Read from the live pages on 27 December 2026.

(must)/(should)/(may) = the page's own strength; unmarked = stated as plain guidance. Paths are under developer.android.com. "Core X" is a core quality id, tested by "T-X". Core ids are the minimum for every app. "Reviewer note" = our reading, not Google's.

## User-experience quality
- Show a distinct, consistent identity; colour, images and whitespace express hierarchy and state. [quality/user-experience]
- Say how and when you bill before install; no payment request straight after launch; consider a free trial behind a paywall. [quality/user-experience]
- Localise text, content and units for each market; deep links open the relevant content directly. [quality/user-experience]

## Core app quality (ids)
- Use Material components instead of platform ones where possible. [docs/quality-guidelines/core-app-quality]
- Core Consistent_UX: same experience for all use cases on all form factors, also when interrupted by calls or network loss. [docs/quality-guidelines/core-app-quality]
- Core State_Preservation, Sleep_Resume: return from Recents or sleep to the exact state; relaunch within minutes restores it as closely as possible; Back never loses edits. [docs/quality-guidelines/core-app-quality]
- Core Line_Length: text lines of 45-75 characters, spaces included, in every language; nothing cut off, no bad wraps in buttons. [docs/quality-guidelines/core-app-quality]
- Core Graphic_Quality: no blur, distortion or pixelation; vectors where possible. [docs/quality-guidelines/core-app-quality]
- Core App_Startup_Time: over 2 s to load needs a progress cue. Core Rendering_Performance: 60 fps (16 ms a frame). Core Stability_ANR: no crashes or freezes. [docs/quality-guidelines/core-app-quality]
- Core System_Sharesheet (should): share through the Android Sharesheet. [docs/quality-guidelines/core-app-quality]
- Core App_Data_Backup, App_Logins_Restoration: data, settings and sign-in survive a move to a new device. [docs/quality-guidelines/core-app-quality]

## Adaptive quality tiers
- Tier 3, Adaptive ready (basic): fills the screen or window, no letterboxing or compatibility mode; critical tasks work; basic keyboard, mouse, trackpad and stylus support. [docs/quality-guidelines/adaptive-app-quality]
- Tier 2, Adaptive optimized: layouts optimised for all sizes and configurations, better input-device support. Tiers 2 and 1 count towards the Play badge. [docs/quality-guidelines/adaptive-app-quality]
- Tier 1, Adaptive differentiated (best): where it applies, multitasking, fold postures, drag and drop, stylus. [docs/quality-guidelines/adaptive-app-quality]
- Test at least (dp): foldables 802x802 and 1024x768, tablets 1024x640 and 1280x800, Chromebook 1600x900, plus a Googlebook (160 ppi). [docs/quality-guidelines/adaptive-app-quality]

## App anatomy and layout
- Three regions: system bars, navigation, body. The body (must) continue under navigation and system bars. [design/ui/mobile/guides/layout-and-content/app-anatomy]
- Margins: 16 dp on compact, larger on bigger screens; body content and actions (must) stay inside and align to them. [design/ui/mobile/guides/layout-and-content/content-structure]
- Lay everything out on an 8 dp grid, with 4 dp steps for icons and type. Specs in dp and sp, never px. [design/ui/mobile/guides/layout-and-content/grids-and-units]
- Group related items by whitespace (implicit) or by cards and dividers (explicit); space like elements equally. [design/ui/mobile/guides/layout-and-content/content-structure]
- Keep primary navigation and key actions within reach, few per view. Never let the keyboard hide an input. [design/ui/mobile/guides/layout-and-content/layout-basics]
- Panes: 1 on compact, 1-2 on medium, several on large. Set a max width: never stretch text, buttons or inputs across a wide screen. A bottom sheet may become a side sheet. Rescale, don't just add small items. [design/ui/mobile/guides/layout-and-content/adapt-layout]
- Start from list-detail, feed or supporting pane. For web pages, prefer the browser to a WebView. [design/ui/mobile/guides/layout-and-content/common-layouts]

## Coming from an iOS design
- Swap the tab bar for a Material navigation bar of five items or fewer, present on every top-level view; profile and settings can move to the top app bar. [design/ui/mobile/guides/foundations/translate-designs]
- App bar title is left-aligned by default. Child views show an up arrow; full-screen modals show a close icon, not "Cancel"/"Done" text. [design/ui/mobile/guides/foundations/translate-designs]
- iOS sheets become full-screen dialogs or bottom sheets; action sheets become bottom sheets; alerts become dialogs. [design/ui/mobile/guides/foundations/translate-designs]
- Segmented controls that switch sibling views become tabs, usually attached to the app bar and swipeable. [design/ui/mobile/guides/foundations/translate-designs]
- Lists: few dividers, no row indicators (chevrons), sizes on the 8 dp grid. [design/ui/mobile/guides/foundations/translate-designs]
- Replace San Francisco, SF Symbols and iOS toggles, fields and pickers; use ripple and Material transitions; no lateral motion between navigation destinations. Check at 412 and 360 dp wide. [design/ui/mobile/guides/foundations/translate-designs]

## Edge to edge and system bars
- Draw backgrounds, dividers and scrolling content under the bars; inset text and buttons. [design/ui/mobile/guides/layout-and-content/edge-to-edge]
- Android 15 enforces edge to edge; older versions need enableEdgeToEdge(). No opaque system bars; status icons need contrast with what is behind them. [design/ui/mobile/guides/foundations/system-bars]
- Status bar (should) be translucent when content scrolls beneath: app bar protection or a gradient matching each pane, never both stacked. [design/ui/mobile/guides/layout-and-content/edge-to-edge]
- Top app bars (should) collapse on scroll, as should a bottom app bar; the navigation bar stays visible. [design/ui/mobile/guides/layout-and-content/edge-to-edge]
- Gesture bar stays transparent, no added background. Three-button bar: translucent over scrolling content, transparent above a bottom bar. [design/ui/mobile/guides/foundations/system-bars]
- No tap or drag targets under system gesture insets; critical UI (must) clear display cutouts. [design/ui/mobile/guides/layout-and-content/edge-to-edge]
- Immersive mode only for more than extra space, with an easy way back to the bars. [design/ui/mobile/guides/layout-and-content/immersive-content]

## Navigation patterns
- Navigation bar: 3-5 destinations at one level; a drawer holds more but is harder to reach. Tabs and bottom app bars are secondary. Large screens use a navigation rail, not a bottom bar; medium may use either. [design/ui/mobile/guides/layout-and-content/layout-and-nav-patterns]
- One FAB at a time, for the top action; secondary actions in the top bar or beside content; rare ones in overflow. [design/ui/mobile/guides/layout-and-content/layout-and-nav-patterns]
- Core Back_Button_Nav, Back_Gesture_Nav: system Back works from every screen and dialog; no custom on-screen back prompts (the app bar's up arrow is separate). [docs/quality-guidelines/core-app-quality]

## Predictive back
- Opt in: default navigation then previews where Back leads: home, another activity or another task; Material sheets and search animate too. [design/ui/mobile/guides/patterns/predictive-back]
- Custom full-screen transition: exit scales 100 to 90%, enter 110 to 100%, fade through at 35% progress. [design/ui/mobile/guides/patterns/predictive-back]
- Shared element: scale to 90%, keep 8 dp from the edge, decelerate. A cancelled gesture restores the original state. [design/ui/mobile/guides/patterns/predictive-back]

## Settings
- Only infrequent preferences; frequent ones sit beside the feature. Leave out version, licences and account management (if merged with Account, keep it reachable signed out); don't repeat or override device settings. [design/ui/mobile/guides/patterns/settings]
- Defaults: what most users would choose, low risk, light on battery and data, interrupting only when important. [design/ui/mobile/guides/patterns/settings]
- Not usually a top-level destination: top bar or menu, last except for Help & Feedback. Call it "Settings", not "Options" or "Preferences". [design/ui/mobile/guides/patterns/settings]
- Group under headings; 15 or more settings need subscreens; a subscreen title (must) match its row's label. [design/ui/mobile/guides/patterns/settings]
- On/off: switch or checkbox. One of several: radio buttons, in a dialog or on a subscreen. Range: slider. A dependent setting sits below its parent and says why it is unavailable. [design/ui/mobile/guides/patterns/settings]
- Labels: key word first, impersonal, no "Don't"/"Never", no generic verb (Set, Change, Manage), no echo of the section title. Secondary text shows status. [design/ui/mobile/guides/patterns/settings]

## Onboarding
- Show value before asking for an account or permission; prefer in-context teaching to a walkthrough. [design/ui/mobile/guides/patterns/onboarding]
- A walkthrough can always be skipped and resumed, and shows progress with a stepper or indicator. [design/ui/mobile/guides/patterns/onboarding]
- Collect the minimum; split long forms, but not one input per screen. State password rules; keep recovery easy to find. [design/ui/mobile/guides/patterns/onboarding]
- Confirm small actions with a snackbar, not a dialog; errors offer the fix, not blame. [design/ui/mobile/guides/patterns/onboarding]

## Help
- Place in secondary navigation: overflow, end of drawer, or settings. Standard labels: "Help", "Send feedback". [design/ui/mobile/guides/patterns/help-content]
- Common problems first, linked to the feature; privacy and terms less prominent. [design/ui/mobile/guides/patterns/help-content]

## Notifications and permission requests
- Core Runtime_Permissions, Permission_Rationale, Graceful_Degradation: ask at the moment of use, not at startup; say why; keep working if refused. Core Minimize_Permissions: ask for the fewest. [docs/quality-guidelines/core-app-quality]
- Before the system prompt, show dismissible in-context UI with the benefit and the cost of refusing; if dismissed, don't show the prompt. (should) Offer notification options in app settings. [design/ui/mobile/guides/home-screen/notifications]
- Never: "haven't seen you in a while", rating requests, greetings, ads for other products (banned by Play), background syncs, self-healing errors. [design/ui/mobile/guides/home-screen/notifications]
- Every notification (must) have a channel. HIGH: time-critical; DEFAULT: e.g. task reminders; LOW: e.g. subscribed content; MIN: non-essential. Core Notification_Quality. [design/ui/mobile/guides/home-screen/notifications]
- Title 30 characters or fewer, no app name; text 40 or fewer, not repeating the title. [design/ui/mobile/guides/home-screen/notifications]
- A tap (must) open directly related UI. Up to 3 actions, none duplicating the tap. [design/ui/mobile/guides/home-screen/notifications]
- Remove stale notifications, group multiples, no branding in the large icon, (must) set lock-screen visibility. [design/ui/mobile/guides/home-screen/notifications]

## Audio behaviour and focus
- Core Audio_Playback_Start (should): within 1 s of the tap, sound starts or a preparing indicator shows. [docs/quality-guidelines/core-app-quality]
- Core Audio_Focus_Request (should): request focus on start, abandon it on stop (automatic when targeting API 31+). Core Audio_Focus_Change (should): stop or lower volume when another app takes focus. [docs/quality-guidelines/core-app-quality]
- Core Audio_Playback_Background (should) support it, and then (must) use a foreground service and a persistent notification with controls; Core Audio_Notification_Style (must): MediaStyle. [docs/quality-guidelines/core-app-quality]
- Core Audio_Playback_Resume: on return, audio resumes or the UI shows it is paused. [docs/quality-guidelines/core-app-quality]
- Reviewer note: the page exempts no short clips. For clips of a second or two, apply start, focus and resume strictly; treat missing background playback as a judgement call, not a clear failure.

## Colour and themes
- Core Theme_Support: light and dark, web content included. [docs/quality-guidelines/core-app-quality]
- Follow system light/dark, dynamic colour and contrast; in-app theme control is an extra; locking to light is discouraged. [design/ui/mobile/guides/styles/themes]
- Dynamic colour from Android 12; always supply a static brand scheme, or devices without it get baseline purple. [design/ui/mobile/guides/styles/color]
- Colour by role token, never hard-coded hex. [design/ui/mobile/guides/styles/color]
- Vivid primary for the key action; neutral surfaces cover most of the UI. [design/ui/mobile/guides/styles/color]
- One meaning per semantic colour throughout; don't rely on red versus green, or on colour alone to show something is tappable. [design/ui/mobile/guides/styles/color]

## Accessibility
- Core Touch_Target_Size: 48 dp or more, even if the visual is smaller. [docs/quality-guidelines/core-app-quality]
- Core Visual_Contrast: 4.5:1 small text; 3:1 graphics and large text (18 pt, or 14 pt bold). [docs/quality-guidelines/core-app-quality]
- Core Content_Description: describe every non-text element. [docs/quality-guidelines/core-app-quality] Decorative ones get a null description; group related elements for TalkBack. [design/ui/mobile/guides/foundations/accessibility]
- Text in sp, body never under 12 sp. Every gesture-only action (e.g. swipe) also needs a visible control or accessibility action. [design/ui/mobile/guides/foundations/accessibility]

## Images and icons
- Vectors first; bitmaps for mdpi to xxxhdpi (1, 1.5, 2, 3, 4x); no fixed text in images; scrim under text on images; adaptive vector launcher icon plus a monochrome one. [design/ui/mobile/guides/layout-and-content/images-graphics]
- One Material icon style throughout. [design/ui/mobile/guides/styles/themes]

## Orientation and foldables
- Never lock to portrait; (must) support rotation. [design/ui/mobile/guides/layout-and-content/postures-and-orientation]
- Core Display_State_Parity, Fullscreen_Display, Orientation_Transitions: same features in every orientation and fold state, no letterbox, no lost state (test with 3 or more quick turns). [docs/quality-guidelines/core-app-quality]
- Content that didn't scroll in portrait shouldn't in landscape; keep text and controls off the hinge; keep cover screens focused. [design/ui/mobile/guides/layout-and-content/postures-and-orientation]

## Passkeys
- Default to passkeys through Credential Manager (Core Credential_Manager), with other ways available; no separate button per sign-in method. [design/ui/mobile/guides/patterns/passkeys]
- Benefits first, button "Create a passkey", then confirm; say "Sign in", not "Log in". Settings list each passkey's manager and dates, with "Delete". [design/ui/mobile/guides/patterns/passkeys]

## Widgets
- Offer one if a single glanceable use case or quick action fits the home screen. [design/ui/mobile/guides/widgets]
- Suggest pinning at a relevant moment, never blocking. [design/ui/mobile/guides/widgets/discovery-promotion]
- Fill the grid cell, resize, follow light/dark and dynamic colour. [design/ui/mobile/guides/widgets/adapt]

## Media and background work
- Core Background_Service_Optimization: no needlessly long services. Core Power_Management: reminders and syncs work with Doze. [docs/quality-guidelines/core-app-quality]
- Core Video_PiP (should): only if the app plays video; the PiP window shows video alone. [design/ui/mobile/guides/home-screen/picture-in-picture]

## Adaptive quality, by tier

Tier 3 is the least every app should reach, tier 2 is optimised, tier 1 is differentiated (desktop, foldables, stylus and so on).

- Tier 3, `Config_Changes`: fills the window in portrait, landscape and multi-window, isn't letterboxed, content doesn't overflow, and state (scroll position, typed text, playback) survives turning, folding and resizing. [docs/quality-guidelines/adaptive-app-quality/tier-3]
- Tier 3, `Multi-Window_Functionality`: fully works in split screen. `Keyboard_Input`, `Mouse_Trackpad_Basic`: works with an external keyboard and mouse. [docs/quality-guidelines/adaptive-app-quality/tier-3]
- Tier 2, `Responsive_adaptive_layouts`: layout chosen by window size class: rail instead of bar, more columns, panes side by side where they make sense. [docs/quality-guidelines/adaptive-app-quality/tier-2]
- Tier 2, `UI_Secondary_Elements`: buttons, text fields and sheets don't stretch across a large screen; a navigation rail replaces the navigation bar. [docs/quality-guidelines/adaptive-app-quality/tier-2]
- Tier 2, `Touch_Targets`: at least 48dp. `Keyboard_Navigation`: the main flow works with Tab and arrows. `Keyboard_Media_Playback`: a key such as Space controls playback. `Hover_States`: where appropriate. [docs/quality-guidelines/adaptive-app-quality/tier-2]

## Gaps
- Adaptive quality: tiers 2 and 3 are summed up above from their checklists; tier 1's separate experience pages were not read.
- Core ids are now names (Back_Button_Nav); codes such as "VX-N1" are gone from the pages.
- The widget quality page was not read.
- Figures and videos were not seen: do and don't pairs rest on their captions.
