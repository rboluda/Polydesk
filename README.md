# Polydesk

**English** · [Español](README.es.md)

**Virtual desktops for Windows 11, inspired by Dexpot.** Free, in English and Spanish.

Polydesk does not use the Windows virtual desktops: it has its own engine, like Dexpot. Each
desktop is a set of windows; when you switch, the windows of the desktop you leave are hidden and
those of the target desktop appear (also on the taskbar and in Alt+Tab).

## Download

Get the latest version from **[Releases](https://github.com/rboluda/Polydesk/releases/latest)**:

| File | For |
|---|---|
| `Polydesk.exe` | Computers with the [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/10.0) (if it is missing, Windows says so and offers to download it). Less than 1 MB. |
| `Polydesk-autocontenido.exe` | Any Windows 11, nothing else to install. About 75 MB. |

When you open it, Polydesk offers to install itself for your user (no administrator rights
needed), with a Start menu shortcut and an entry in "Installed apps" to uninstall it. It can also
run without installing.

> Windows SmartScreen may warn that it is an unrecognized app, because the executable is not
> signed. Click "More info" → "Run anyway".

Polydesk **updates itself**: it tells you when a new version is available and installs it with
one click.

The interface follows the Windows language (Spanish, or English otherwise); you can change it in
Settings → General.

## What it does

- Up to 20 named desktops, each with its own wallpaper.
- **Desktop thumbnails on the taskbar**, like the Dexpot pager, with all monitors: click to
  switch, mouse wheel for next or previous, larger preview when hovering, and **drag a window
  from one thumbnail to another** to send it to that desktop.
- **Visual manager** (`Alt` + the key left of 1, which is `` ` `` on US keyboards): all desktops
  full screen; drag windows from one to another.
- **All windows** (`Alt+Shift` + that same key): the windows of every desktop in a grid, with
  search by title.
- **Rules**: windows of a program (or with a given title) go to a desktop automatically, or show
  on all of them.
- **Window menu** (right- or middle-click on the title bar, or `Alt+Shift+Space`): send to another
  desktop, show on all desktops, always on top, transparency, minimize, maximize, close and the
  program's own menu (also with Shift + right-click).
- Switch desktops by moving the mouse to the screen edge, even while dragging a window to take it
  with you.
- Transitions (fade or slide), desktop icons hidden on the desktops you choose, and mouse wheel
  over the taskbar.
- Configurable hotkeys, on-screen notice and a tray icon with the desktop number.
- **No window gets lost**: all of them are shown when you exit, and if Polydesk ever closed
  abruptly, it recovers the hidden ones the next time it starts. When it restarts (for an update, for
  example) every window goes back to its desktop.

## Privacy

**No program can switch your desktop.** If your browser with your bank is on desktop 2, you are on
desktop 1 and click a link in an email, the link opens in that browser, but over there: Polydesk
does not move and the window never shows, not even for a moment (hidden windows are invisible). A
discreet notice tells you which program and which desktop, never the window title, and if you
click it you go there yourself. Everything is chosen in Settings → Privacy, where you can also
blur the thumbnails of the other desktops.

If you open the program yourself (from the taskbar, Start, the desktop or File Explorer) and, instead
of opening another window, it brings out the one it has on another desktop, Polydesk brings it to
where you are. This can be changed too.

## Default hotkeys

| Action | Hotkey |
|---|---|
| Go to desktop 1…10 | `Alt+1` … `Alt+0` |
| Send the active window to desktop 1…10 | `Alt+Shift+1` … `Alt+Shift+0` |
| Next / previous desktop | `Alt+PageDown` / `Alt+PageUp` |
| Visual manager / all windows | `Alt+` key left of 1 / `Alt+Shift+` key left of 1 |
| Polydesk menu for the active window | `Alt+Shift+Space` |
| Pin or unpin the active window on all desktops | `Alt+Shift+P` |

Everything can be changed in Settings (tray icon → "Settings…").

## Administrator windows

Windows does not let a normal program hide windows of programs running as administrator. In
Settings → General, "Start Polydesk with Windows" → "As administrator, without prompting" makes
Polydesk start elevated at every sign-in (it asks for permission only once).

## Issues and suggestions

You can report them in [Issues](https://github.com/rboluda/Polydesk/issues).

## License

Polydesk is free, but it is not open source. See the terms of use in [LICENSE.md](LICENSE.md)
([en español](LICENCIA.md)).
