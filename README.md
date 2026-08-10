<h1 align="center">Reesha Ink</h1>

<p align="center"><b>Draw on top of anything on Windows.</b></p>

<p align="center">
  Slides, a browser, a design, the desktop itself — annotate what is already on screen,<br>
  wipe it, and carry on. No canvas to open. No file to manage.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10 or 11">
  <img src="https://img.shields.io/badge/64--bit-only-444?style=for-the-badge" alt="64-bit">
  <img src="https://img.shields.io/badge/No%20runtime%20needed-2EA043?style=for-the-badge" alt="No runtime needed">
</p>

<p align="center">
  <a href="https://github.com/ix98/ReeshaInk/releases/latest">
    <img src="https://img.shields.io/badge/⬇%20Download%20the%20latest%20version-1F6FEB?style=for-the-badge" alt="Download">
  </a>
</p>

---

## The idea

Reesha Ink lays an invisible sheet over every monitor.

While you are drawing, the sheet catches the mouse. The moment you pick the **cursor** tool it
becomes click-through, and Windows behaves exactly as though the app were not running — you
click, scroll, type and drag as normal, with your marks still sitting on top.

That single switch is the whole app. Everything else is what you draw with.

---

## What it does

| | |
|:--|:--|
| ✏️ **Pen** | Freehand ink, in any colour and thickness. |
| 🖍️ **Highlighter** | A wide, flat, half-transparent tip that stays even — scrub back and forth over a paragraph and it will not darken where it crosses itself. |
| ⬡ **Seven shapes** | Line, arrow, rectangle, circle, star, hexagon and cross, behind one button. Hold **Shift** to keep them perfectly regular. |
| 🔤 **Text** | Click where it belongs and type it, choosing the font and size as you write. |
| ✥ **Move** | Grab any shape, stroke or caption and drag it somewhere else. No selecting first. |
| ↩️ **Undo & redo** | One history across every monitor — ink, shapes, text, erasing, even clear-all. |
| 📝 **Notes** | A plain text pad that is kept between sessions, unlike the ink. |
| 🎨 **Favourites** | Mix your own colours and keep them. No limit. |
| 🖥️ **Every monitor** | Multi-monitor and per-monitor DPI aware, rebuilt when you plug a display in or out. |
| 🔄 **Self-updating** | Checks quietly on startup and only speaks up when there is genuinely something newer. |

---

## Install

Download the latest **`ReeshaInk-Setup.exe`** from the
[**Releases page**](https://github.com/ix98/ReeshaInk/releases/latest) and run it.

It installs for your account only, so there is no admin prompt, and it offers a desktop
shortcut — already ticked. Nothing else is needed; everything it runs on is bundled inside.

> [!NOTE]
> The installer is not code-signed, so SmartScreen will warn the first time you download each
> new version. Choose **More info → Run anyway**.

---

## Using it

### The two modes

Reesha Ink is always in one of two states, and the first button on the toolbar is the switch.

| Mode | What happens |
|:--|:--|
| **Cursor** | The overlay is click-through. Windows works normally. This is where it starts. |
| **Drawing** | Any other tool captures the mouse across every monitor. Clicks go to the ink. |

Press <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>D</kbd> to flip between them from anywhere — it
remembers the tool you were last drawing with. There is no marker on the screen itself; the
selected tool on the toolbar is how you tell which mode you are in.

### Shapes, and the Shift key

The shapes button draws the last shape you used — open its flyout to pick another. Drag to
size it and the outline previews as you go.

Holding <kbd>Shift</kbd> while you drag keeps a shape honest: a **square** instead of a
rectangle, a **circle** instead of an ellipse. For the line and the arrow it snaps to the
nearest 45° instead, which is how you get a truly horizontal underline. The arrow's head lands
on the end you drag *to*, so it points where you finish.

### Text

Click where the text should go and a small dialog opens. Type it there, pick the font and size,
and press <kbd>Enter</kbd>. <kbd>Shift</kbd>+<kbd>Enter</kbd> gives you a second line;
<kbd>Esc</kbd> cancels. It takes the current ink colour.

### Getting rid of things

The **eraser** removes whole strokes rather than pixels, so touching any part of a line takes
the line. It works on text too. **Clear** wipes every monitor at once, and undo will bring it
all back — even that.

### Colour and thickness

Eight presets sit on the second row, with an RGB picker beside them for anything else and a
slider that sets the stroke width — the same slider scales the eraser and the highlighter tip.

The **Favourites** row below is yours to fill: press **+**, mix a colour, press **Add**. It
only ever collects what you deliberately put in it, and it is saved between sessions.
Right-click a favourite to remove it.

### Notes

The ink is deliberately throwaway — never saved, and cleared if you change your display setup.
The notes pad is the opposite: plain text, kept between sessions, and reopening it brings
everything straight back. It is for the things that have to outlive the annotation — a link
someone read out, a number, a list of points to come back to.

---

## Hotkeys

These work no matter which application has focus.

| Shortcut | |
|:--|:--|
| <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>D</kbd> | Switch between drawing and the cursor |
| <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>C</kbd> | Clear everything, on every monitor |
| <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>Z</kbd> | Undo |
| <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>Y</kbd> | Redo |
| <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>Q</kbd> | Quit |

They use <kbd>Ctrl</kbd>+<kbd>Alt</kbd> rather than the familiar <kbd>Ctrl</kbd>+<kbd>Z</kbd>
and <kbd>Ctrl</kbd>+<kbd>Y</kbd> on purpose. These are *global* shortcuts, and claiming the
plain ones would take undo away from every other program on your machine for as long as Reesha
Ink was running.

If another application already owns one of them, Reesha Ink says so once at startup and carries
on — every shortcut also has a button on the toolbar.

---

## Worth knowing

> [!TIP]
> Clicking a tool gives the toolbar focus, which can drop a PowerPoint slideshow out of
> presentation mode. Use <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>D</kbd> to start drawing instead
> and the slideshow is never disturbed.

- The toolbar stays on screen in both modes — the cursor button on it is how you get Windows
  back with the mouse. Minimise it if it is in the way; it keeps working.
- Changing your display setup clears the ink. The overlays are rebuilt to match the new layout,
  and old strokes would land in the wrong places.
- Your toolbar position, colours, favourites, pen width and text style all come back next time.
  The selected tool does not — it always starts on the cursor, so it stays out of your way until
  you ask for it.

---

<p align="center">
  <sub>© SUL6AN · Free to use and share · Not open source — this repository distributes the application, not its source code.</sub>
</p>
