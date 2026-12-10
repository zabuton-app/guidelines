# 01 Layout

## App Shell

Every app uses a two-column structure: left rail + content.

```tsx
<div className="flex h-full">
  <AppRail />
  <div className="min-w-0 flex-1">{/* content */}</div>
</div>
```

- Always put `min-w-0 flex-1` on the content side (prevents accidental horizontal scrolling)
- meguri draws its own title bar across the top of the window, above the rail ([meguri#578](https://github.com/zabuton-app/meguri/issues/578)). `titleBarStyle: "hidden"` hides the native one. The bar and the rail share one color and read as one frame, and the content is a bordered, rounded panel set into it. The bar holds the current screen's header (meguri's Home header: the path, the search box in the middle, the toolbar), with the window buttons at one end: Windows and Linux get the app's own minimize, maximize/restore and close buttons, and macOS keeps the OS's traffic lights. The end is a user setting ("Window buttons"), left by default on macOS and right elsewhere; "None" hides them, for tiling window managers, on any OS. Do not set `frame: false`, and hide the menu with `autoHideMenuBar: true` + `Menu.setApplicationMenu(null)`
  - Exception: kizami's window is a tray popup (frameless, transparent with rounded corners, always on top), so it keeps `frame: false` and draws the same frame itself: the title bar has the logo, the screen title, and only a mini-mode button and a close button that hides the popup to the tray (no minimize or maximize). The rail and the panel follow this chapter as in meguri
- **Exception**: An app with no navigation items, where the rail would hold only the logo and the settings button, may drop the left rail and consolidate everything into a single top bar. In that case, put the logo at the left end and the app-wide actions (settings button, etc.) at the right end
  - Even when there are multiple screens, this exception applies if there is no navigation back and forth between them and the transition is linear
  - In an app that already has a vertical tool palette inside the content area, adding a rail would put two vertical strips with different meanings side by side. That is exactly the confusion this chapter is meant to prevent, so the exception takes priority
  - Without the rail there is no frame for the title bar to share a color with: an app that draws its own title bar gives it, and a status bar along the bottom, the app's background color (`bg-bg`), not `chrome`. The title bar and the toolbar below it read as one strip; a status bar keeps its `border-t border-border` line

## Left Rail (Slack Style)

Place a fixed-width vertical rail at the left edge of the screen. It is not collapsible.

```text
┌────┐
│ 🅰 │ ← App icon (top, fixed)
├────┤
│ ◻ │ ← Content-dependent items (scroll area)
│ ◻ │    meguri: workspaces / collections
│ ＋ │
├────┤ ← Divider h-px w-8 bg-border
│ ⚙ │ ← App-wide actions (bottom, fixed)
└────┘
```

- Container: `<nav className="flex h-full w-16 shrink-0 flex-col items-center gap-2 bg-chrome pb-3 pt-1 text-fg">`. In an app with its own title bar (meguri, kizami), the rail is part of the frame: it has the title bar's `chrome` color and no border of its own.
- The width is fixed at `w-16` (64px)
- Put content-dependent items in a `ScrollArea` (`min-h-0 w-full flex-1`, `viewportClassName="px-1 pt-1"`) so that the rail itself does not grow even with many items
- Reordering items uses dnd-kit (`restrictToVerticalAxis` + `restrictToFirstScrollableAncestor`, `activationConstraint: { distance: 4 }`, `animateLayoutChanges: () => false`) and is allowed vertically only
- The fixed actions at the bottom must include a "Settings" button (`Settings` icon)

## Logo Placement

- Show the app logo at the top of the rail using `logo/app-256.png` with `size-[50px] shrink-0`. This is the only place the logo appears in the UI. In an app with its own title bar (meguri, kizami), the logo still heads the rail's column: it sits in the title bar right above the rail with `size-9 shrink-0`, and comes down to the top of the rail (`size-[50px]`) while the window buttons take the bar's left end
- In an app without a left rail (the exception above), show `logo/app-256.png` at the left end of the top bar with `size-8 shrink-0`. The "one place only" principle still applies
- Put logo assets in each repository's `logo/` directory with shared names: `app-{32,64,128,256,512}.png`, `appicon-1024.png`, `tray-{16,32,64,256}.png`
- The tray icon is embedded as base64 (`TRAY_ICON_BASE64`) in `electron/main.ts`

## Tray Icon

**Every app must keep an icon in the system tray (the menu bar on macOS, the notification area on Windows).** This is required without exception, both for tray-centric apps (刻) and for window-centric apps (巡).

- Use `logo/tray-{16,32,64,256}.png` with a background on every platform (including macOS). Do not pass `--no-tray` when generating with the `icon-gen` skill (see [08 Logo](08-logo.md))
- Do not use a template image (`setTemplateImage(true)`) on macOS either. Turning a tray icon with a background into a template fills in the entire rounded background and makes the glyph invisible
- Put the app's display name (single kanji) in the tooltip
- Left click shows (or toggles) the window
- The context menu includes at least "Open" and "Quit". The labels are subject to i18n (see [07 i18n](07-i18n.md))
- Create the tray after `app.whenReady()` and `destroy()` it when the app quits

## App-Specific Panels

App-specific panels inside the content area (such as a `w-64` info panel on the right) are left to each app's discretion. However, they must not duplicate the role of the left rail (global navigation and the path to settings).
