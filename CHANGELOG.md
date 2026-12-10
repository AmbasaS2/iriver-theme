# Changelog

## v2.1.1 maintenance — targeted layout refinements (2026-12-10)

- Improve scrolling in native Prompt Itemization dialogs and the prompt editor, without overriding unrelated extension dialogs.
- Match the character editor's avatar-controls horizontal padding, scoped to the native character form.
- Allow desktop side panels more height; leave mobile and moved panels unchanged.
- Preserve all other CSS, visibility rules, palettes, theme settings, and lorebook sorting.

## v2.1.1 maintenance — show lorebook sorting (2026-12-10)

- Restore the native lorebook entry sort dropdown so users can select ordering and custom drag sorting without another extension. The separate memo-backfill control remains hidden as before.
- Preserve every other theme rule and JSON setting.

## v2.1.1 maintenance — restore compact UI (2026-12-10)

- Restore the original intentional visibility rules for deprecated Extras API controls, manual slider input tips and sampler help, duplicate World Info headings, lorebook sorting and memo-backfill controls. Keep the native localized expand label; do not reintroduce hard-coded Korean text.
- Give native Quick Reply buttons content-based width and single-line labels; wrap whole buttons rather than splitting short labels, and truncate exceptionally long labels within the available width.
- Preserve all earlier compatibility fixes, rounded corners, spacing, palettes, icons and timing defaults. All other JSON settings unchanged.

## v2.1.1 maintenance — restore compatibility fixes (2026-12-10)

- Restore compatibility rules lost during the December 2 design restoration (commit `05442bde`, following `c278203f`): native character, group and persona lorebook controls suppress unintended selection, drag and touch callouts while excluding explicitly draggable controls; narrow chat headers wrap; chat and composer flex items may shrink without intrinsic minimum-size overflow.
- Restore scoped native UI selectors for drawer icons, buttons, dropdowns, input controls, sliders, checkboxes, floating panels, section headings, message names and timestamps. Apply the same scoping to hover/press and soft-key feedback while retaining explicit Quick Reply support.
- Keep the later touch-only protections, mobile WebKit fixes, theme-specific artwork and colors, current rounded corners, localized extension header, Quick Reply layout and both enabled timing defaults.
- All 24 JSONs and 13 ZIPs updated together; source/ZIP payload, CRC and settings checks passed. Physical device and full installed SillyTavern rendering still need confirmation. Version unchanged.

## v2.1.1 maintenance — composer spacing (2026-12-10)

- Reduce the native composer top padding from 6px to 3px, keeping both horizontal sides and the bottom unchanged.
- Remove redundant vertical margins/padding from the native Quick Reply bar and its ordinary button groups; retain 3px row spacing, existing button sizes, colored-set backing, popout behavior and native layout. No Custom Preset Manager selectors or third-party toggle integration.
- Synchronize all 24 theme JSONs and 13 ZIPs. Exact CSS diff, existing settings, archive payloads and CRCs checked. Installed SillyTavern and device visual testing remain unverified.

## v2.1.1 maintenance — Quick Reply (2026-12-10)

- Compact native Quick Reply buttons in the bar and popout: 25px minimum height/width, 90% relative font size, rounded 6px corners, smaller padding and icon spacing. Ordinary sets use a 3px gap; colored sets keep their native spacing and color treatment. Preserve the existing soft-key effects.
- Style context menus with the theme palette, visible group titles, subtle separators and no extra shadows. Only menus without expandable child items receive the 40vh/40dvh scroll limit, avoiding clipping nested menus. Keep the separate context expander and native click behavior, visibility, wrapping and positioning.
- Nine isolated Chromium fixture cases (three viewport widths and three font sizes) passed size, spacing, corner, expander-click, visibility, leaf scrolling and branch overflow checks. Full SillyTavern and physical-device rendering remain unverified.
- Update all 24 theme JSONs and 13 ZIPs together. Preserve all other theme settings; no version bump.

## v2.1.1 maintenance — extension header (2026-12-10)

- Keep the Extensions heading on one line and allow localized toolbar controls to wrap instead of squeezing the heading vertically. Preserve native translation, font-family inheritance and user font scaling.
- Verified 30 isolated Chromium layout cases across Korean, English and German labels, five widths (280–640px), and two font sizes. Full SillyTavern/device rendering remains unverified.
- Synchronize all 24 theme JSONs and 13 download ZIPs; preserve all other settings.

## v2.1.1 maintenance (2026-12-10)

- Unify softly rounded native control and lorebook-card corners (6px containers, 4px chips). Native prompt list retains its outline. Keep flat rows, independent lore library/device artwork and existing chat styling.
- Remove obsolete Chat Completion Tabs shadow/blur overrides and hard-coded Korean labels. Restore native localized labels, lorebook sorting/memo actions, sampler help and Extras API controls.
- Scale the lorebook selector and composer persona controls with the user's font size. Limit generic input/slider/checkbox styling to native UI scopes or conventional native classes; restore visible focus indicators for affected controls.
- Enable message generation timers and chat timestamps by default in all 24 variants. Other stored theme options are unchanged. All 13 download archives rebuilt and checked against their source payloads. Static/package checks only; full SillyTavern and physical-device visual testing remain unverified.

## v2.1.1 maintenance (2026-12-05)

- Restore icon-only hover and press feedback for composer toolbar icons without gray background fills; keep Quick Reply soft keys, other controls and mobile drag protection unchanged.
- Finalize the selected borderless soft-key design (option 3): a single 1px inset lower lip, palette-matched faces, and a reversed upper lip during press. Apply the same appearance to Quick Reply buttons, including their popout. Preserve selected and disabled state distinctions, all existing button scope exclusions, and navigation/composer icon feedback.
- CSS-only visual change; no layout, palette, dialogue, mobile drag protection or extension changes. Chromium desktop/touch fixtures using Blueberry Cheesecake, Plum Milk and Riddle Diary passed checks for normal and Quick Reply keys, selected/disabled states, button geometry, hover/press, release and exempt controls. Full SillyTavern and physical-device testing remain unverified. All 24 theme JSONs and 13 ZIPs synchronized.

## v2.1.1 maintenance (2026-12-05)

- Restrict soft keys to SillyTavern's conventional `.menu_button` class (including quick replies), rather than arbitrary HTML buttons, inputs or pagination items. Remove unqualified native button/input selectors from the new hover feedback as well. This restores independently styled extension controls, including Folio's names, memos, portraits and actions, without extension-specific exceptions.
- Navigation drawer icons now respond by icon color and opacity only, with no added hover/press background; status warning colors are preserved. Retain existing composer feedback, mobile drag protection, and World Info auto-height (confirmed once in every variant). Avatar-control padding and HotSwap layout are unchanged.
- Representative Plum Milk and Riddle Diary Chromium fixtures passed mouse/touch tests for native keys, quick replies, Folio-style and other independent controls, selected/disabled states and transparent navigation feedback. Actual installed SillyTavern and physical devices remain unverified. Rebuilt and checked all 24 theme JSONs and 13 ZIPs.

## v2.1.1 maintenance (2026-12-05)

- Give ordinary action buttons and settings icon buttons palette-derived soft-key faces, 6px corners, an inset 1px rim and a subtle lower lip. Preserve flat information surfaces, input fields, navigation/chat icons, tags and drag controls. Pressed keys use an inset top lip without moving or resizing; selected and disabled states remain visually distinct. Existing mobile drag protection and hover/tap feedback remain intact.
- CSS only; no scripts or observers. Representative Plum Milk and Riddle Diary Chromium fixtures verified desktop hover/press, touch-mode forced pseudo-states and tap release, button dimensions, selected/disabled and excluded controls. Actual touch-press appearance and full SillyTavern/extension/device regression remain unverified. All 24 theme JSONs and 13 stable ZIPs synchronized.

## v2.1.1 maintenance (2026-12-05)

- Extend native text-selection, image-drag and touch-callout protection to touch-only settings and action buttons, lorebook controls, character/persona avatars and background thumbnails. Preserve the existing character globe rule and button feedback. Exclude known drag/sort/resize handles, draggable containers, editable fields, chat text and attached media; do not change pointer events or touch-action.
- CSS only; no new scripts or event handlers. Representative Chromium desktop/touch fixture checks passed for protected and exempt elements, clicks and a synthetic long press. Real-device iOS/Android and third-party extension compatibility remain unverified. All 24 themes and 13 stable ZIPs synchronized.

## v2.1.1 maintenance (2026-12-05)

- Add palette-matched hover and pressed feedback to enabled buttons and top-bar/chat action icons. Mouse hover uses a 150ms transition (respecting reduced motion); touch uses momentary `:active` and native tap highlight without the new persistent hover rules. Keep selected filled-button styling, disabled controls, dimensions and existing theme settings intact.
- CSS only; no scripts or event listeners. All 24 themes and 13 stable ZIPs updated. Representative Chromium mouse and touch-emulation checks passed; physical iOS and Android testing pending.

## v2.1.1 maintenance (2026-12-05)

- Let the open World Info drawer and its editor grow with their contents on mobile Apple WebKit (up to 1000px), instead of forcing a viewport-height panel. Preserve existing max-height, scrolling, desktop and non-WebKit-mobile CSS, palettes and dialogue styles.
- Applied only within the existing Apple WebKit layout section of all 24 JSON variants; rebuilt all 13 stable download ZIPs. Physical-device visual testing pending.

## v2.1.1 maintenance (2026-12-02)

- Prevent native selection, image drag and touch callouts on the character lorebook globe only. Preserve the original button size, layout, click/long-press handler, theme settings and all other CSS.
- Rebuilt all 24 JSON variants and 13 download ZIPs. Physical-device long-press confirmation pending.

## v2.1.1 — iPad portrait top-bar width (2026-11-17)

- Fixed Safari/WebKit tablet widths of 768–1000px: the `#top-bar` background now retains SillyTavern's full viewport width instead of shrinking to `--sheldWidth`, matching the actual top menu button holder.
- Preserved the existing `--sheldWidth` behavior at widths of 1001px and above, and left the phone layout unchanged.
- Made this local CSS adjustment in all 24 theme JSONs; palette values, dialogue styles, and unrelated CSS remain unchanged.
- Rebuilt all 13 stable download ZIPs (12 color ZIPs and the complete ZIP). Verified source JSON changes, compressed JSON payload round trips, CRC-32 values, ZIP entry names and archive structure. The original `archive/v2.1/` release remains intact.
- Static/package verification completed. Physical iPad Safari visual testing is still pending.

## v2.1 — GitHub distribution of the existing Notion release

- Preserved the original 12 colors and 24 SillyTavern UI theme JSON files without editing their settings or custom CSS.
- Added stable downloads (complete ZIP and one ZIP per color), individual JSON paths, preview assets, and English/Korean instructions.
- Archived the original Notion v2.1 ZIPs under `archive/v2.1/` for rollback.
- This is a **distribution/packaging change**, not a new theme version or a visual redesign.

Future fixes should edit the affected source JSONs in `themes/`, rebuild stable ZIPs with `python3 tools/build_downloads.py`, verify all 24 variants, and document the change before publishing.
