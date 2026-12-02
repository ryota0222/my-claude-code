---
name: "application-icon-design"
description: "Design product icons that read at their real size, following Apple, Google (Android), and Microsoft icon guidelines: app icons (Dock, home screen, Start, taskbar), menu bar / tray / status icons, and favicons. Use when creating or changing any of these. Not for icons inside the screen (use ui-design-base)."
---

# Application icon design

Icons are seen tiny, on backgrounds you do not control, next to icons made by professionals. One that looks fine large in an editor often fails at its real size. This skill is about deciding what an icon must say, following the platform's own guidelines, letting the user choose between real candidates, and checking at real size.

Scope: app icons, menu bar / tray / status icons, favicons. Icons inside the screen follow `ui-design-base`.

## 0. Sources

The platform guidelines are the authority; this skill summarizes them and adds how to work. They change between OS versions (Apple's app icon page changed in 2025 and twice in 2026), so read the current page before relying on any number below.

- Apple HIG, App icons: <https://developer.apple.com/design/human-interface-guidelines/app-icons>
- Apple HIG, Icons (interface icons, glyphs): <https://developer.apple.com/design/human-interface-guidelines/icons>
- Apple HIG, The menu bar (menu bar extras): <https://developer.apple.com/design/human-interface-guidelines/the-menu-bar>
- Android, Adaptive icons: <https://developer.android.com/develop/ui/compose/system/icon_design_adaptive>
- Microsoft, Windows app icon design: <https://learn.microsoft.com/en-us/windows/apps/design/iconography/app-icon-design>

Summaries below were checked against these pages on 2026-12-03.

## 1. Decide first

Write these down before drawing:

- **The one idea**: what captures the essence of the product. Prefer a literal, widely understood metaphor (an envelope for mail); use an abstract one only when no literal one exists. One metaphor is best; Microsoft allows at most two. Test: can someone tell what it is without the label?
- **Where it appears and at what sizes**: list each place (Dock or home screen, Settings, notifications, menu bar, browser tab) and its smallest size
- **Which appearances it must survive**: light and dark, and the platform's tinted or monochrome modes (Apple: default, dark, clear, tinted; Android: themed icons from a monochrome layer; Windows: light and dark taskbar and Start, over wallpaper and accent colors)
- **Which platforms**: keep one recognizable design across all of them, adapted to each platform's shape rules

## 2. Show candidates, let the user choose

Icons are taste decisions. Do not settle on one alone.

- Make 3–4 candidates that differ in idea, not 4 variations of one idea
- Check every candidate for breakage (section 8) before showing it. A broken candidate makes the user judge the bug, not the idea
- Show them side by side at their real sizes, on light and dark backgrounds, next to typical neighboring icons when possible
- One line per candidate: what it says and its trade-off. Mark the one you recommend
- When the user rejects one, find out which part failed (the idea, the shape, the legibility) before redrawing

## 3. App icons: shared principles

All three platforms agree on these:

- **Simple**: a minimal number of shapes, a distinctive silhouette, no detail that disappears at small sizes. Avoid extremes of thick and thin, very thin lines, and sharp corners
- **Simple background**: a solid color or a subtle gradient that puts the emphasis on the main shape. You do not need to fill the whole canvas. (App icons are the one place gradients are normal; keep them smooth and subtle, never a glow or a reflection)
- **No text unless essential**: the app name already appears next to the icon, and text in an icon is too small, unlocalized, and cluttered. A single initial as a mnemonic is the most you should allow. Never words like 「New」 or 「Play」
- **Illustration, not photos, screenshots, or copies of UI controls**
- **Let the system do effects**: do not draw your own shadows, highlights, bevels, blurs, or glows (Apple applies these dynamically; Windows asks for few layers and restrained shadows)
- **Let the system do the shape**: supply unmasked, full-bleed square layers (or the platform's layer set) and let the system round or crop them. Keep the main content centered, inside the safe zone
- **Contrast on any background**: use dark, medium, and light values; Microsoft asks that at least half of the icon reach 3:1 contrast on both light and dark themes. Do not rely on color alone
- **Consistent across appearances**: keep the same core features in dark, tinted, and monochrome versions. Base the dark version on the light one, with less bright colors
- Take the main color from the product's accent so the icon and the product feel like one thing

## 4. App icons: platform specifics

| Platform | What to supply | Key rules |
| --- | --- | --- |
| iOS, iPadOS, macOS | 1024×1024 px square, layered (Icon Composer) or a single bitmap | Background layer plus one or more foreground layers; the system adds Liquid Glass effects and rounds the corners. Foreground shapes with clearly defined edges, no soft or feathered edges. Vector layers preferred. Provide or let the system generate dark, clear, and tinted variants |
| watchOS, visionOS | Square (watchOS 1088×1088 px, visionOS 1024×1024 px) | Masked to a circle; center the content carefully. watchOS: no black background |
| tvOS | 800×480 px, 2–5 layers | Parallax; keep a safe zone, since the system crops foreground layers more |
| Android | Foreground and background layers at 108×108 dp, plus a monochrome layer | Device makers apply their own mask (circle, squircle, ...). Logo at least 48×48 dp and within the central 66×66 dp safe zone; the outer 18 dp on each side is for masking and effects. Clear edges, no mask or shadow around the outline |
| Windows | Assets at the required scales; optional light and dark theme variants | Designed on a 48×48 grid; rounded corners at 2px (outer) and 1px (inner) at 48×48. Few layers, subtle gradients (one or two steps, around 120°) |

When a host only takes a finished bitmap and does not mask it (a web-based app wrapper, a custom launcher), draw the platform's shape yourself using the official templates' grid, so the icon still sits well next to system icons.

## 5. Menu bar, tray, and status icons

From Apple's menu bar extras and icons guidance (for the Windows notification area, check Microsoft's current guidance rather than assuming the same rules):

- Use a symbol (an SF Symbol, or a custom icon in the same style), drawn in black and clear only, so the system can tint it for light and dark menu bars and the selected state. Do not rely on color
- The macOS menu bar is 24pt tall; the icon must read at that height with room around it
- No letters or words in the image. If an exact number matters, put it in the item's text title next to the icon
- It may carry state through shape (a fill level, a ring, a mark for "all done"). Use a few discrete steps and keep the empty and full states clearly different
- Match the stroke weight of interface icons and nearby text; center optically, not just geometrically
- Provide an accessibility label
- Clicking it opens a menu, not a popover, unless the function is too complex for a menu
- Let people choose whether to show it (a setting, offered during setup), and do not rely on it being visible: the system hides extras when space runs out. Offer the same functions elsewhere too (a Dock menu, the app window)

## 6. Favicons

- A simplified form of the app icon made for 16px and 32px, not the app icon shrunk down
- Check it in a real browser tab in both light and dark browser themes

## 7. Production

- Prefer vector sources (SVG, PDF). Convert text to outlines. Use PNG for raster artwork and gradients that need it
- For bitmaps, render every pixel density the platform uses (1x, 2x, 3x), or draw in code at the device pixel ratio when the icon changes with state; cache generated images per state
- Keep the source (vector file or drawing code) with the product

## 8. Review

Do this after every drawing, before showing candidates and again before shipping. Look at an actual render, never only at the code or the description of the icon.

### 8a. Is it broken?

Render the exact code or file that ships (not a separate mock), enlarged (at least 512px) and at real size, and compare it with what the icon is meant to show:

- [ ] No stray marks: leftover dots, lines, or shapes from unused or zero-size paths
- [ ] Joins are clean: strokes meet where intended, arrowheads sit on and point along the end of their line, no gaps or overshoots
- [ ] Nothing is clipped by the canvas, the mask, or the safe zone, and nothing sits off center unintentionally
- [ ] Overlaps are intended: shapes in front cover only what they should; knocked-out shapes (a check cut into a circle) are fully cut out
- [ ] Edges are crisp at small sizes: no blurry half-pixel strokes, no fringe of semi-transparent pixels around the outline
- [ ] Outside the icon body is transparent where the platform expects it, and the file is within the host's size limit
- [ ] Every state or variant renders (dark, tinted, each progress step of a status icon, the "all done" state), not only the default

If anything fails, fix it and render again before going on.

### 8b. Does it work?

Look at the icons at their real size in place, not enlarged in an editor.

- [ ] Says one thing; a first-time viewer can tell what without the label
- [ ] Legible at the smallest size it appears, on light, dark, and tinted or monochrome appearances
- [ ] No text beyond an essential initial; no photos, screenshots, or copied UI controls
- [ ] No hand-drawn shadows, glows, or bevels; supplied unmasked with content inside the safe zone
- [ ] Checked against the current platform guideline page, not memory
- [ ] Status icons: black and clear only, no letters, states distinguishable at a glance, accessibility label present
- [ ] Shares a motif and color with the product and its other icons
- [ ] The user chose it from real-size candidates
