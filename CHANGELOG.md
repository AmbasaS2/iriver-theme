# Changelog

## v2.1.1 maintenance (2026-12-02)

- Kept the 12 palettes and both dialogue styles. All 24 themes still import as self-contained SillyTavern JSON files.
- Gave the character-panel lorebook buttons larger touch targets. Suppressed native selection, drag and callouts on character, chat, group and persona lorebook buttons and the enabled swipe counter. Guarded character list long presses from native callouts and avatar image dragging on touch screens. SillyTavern still handles tap, long press and modifier-click.
- Expanded top-bar icon hit areas on touch screens and let the chat flex around the composer as the layout viewport changes. Preserved the hidden composer placeholder and restored keyboard focus rings on native controls. Scoped the top-bar rules while retaining their original priority for user CSS.
- Improved wrapping in narrow message headers and the reasoning toolbar, and applied the existing code-block treatment to reasoning text. Kept the native lorebook sort and fill-empty-title controls hidden.
- Scoped generic form, drawer, avatar and scrollbar styles to the SillyTavern surfaces that use them, giving extension-owned overlays room to apply their own styles. The standalone character editor, completion prompt editor and character list scrollbar retain iRiver styling. Native bulk tag controls and bulk-dialog avatars retain their original styles.
- Rebuilt the complete ZIP and all 12 color ZIPs with the existing filenames.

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
