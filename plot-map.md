# A map of plot.html

plot.html is the Portion Plotter: one file, about 5,150 lines. This map says which part of the file does what.

**Two ways to jump to a spot in VS Code:**
- **Ctrl+G**, type a line number, Enter.
- **Ctrl+F**, type the **search words** from the tables below. This always works, even after the file changes and the line numbers drift.

Line numbers are as of December 17, 2026. The Play tab moved on December 18, so lines after about 650 are now up to 100 lines off: use the search words there.

---

## The big picture: three kinds of code in one file

A web page file holds three different languages, one after another:

| Part | Lines | Language | What it is | Looks like |
|---|---|---|---|---|
| **1. Looks** | 11 – 590 | CSS | Colours, sizes, fonts, themes, the printed report's layout | `.drop { border: 2px dashed ... }` |
| **2. The page** | 592 – 1100 | HTML | Every button, box, tab and label that you see | `<button id="...">Export</button>` |
| **3. What it does** | 1265 – 5125 | JavaScript | Reading files, drawing the graph, every click and key | `function draw() { ... }` |

They connect by **names**:
- The HTML gives a thing a name, such as `id="readout"` or `class="drop"`.
- The CSS styles that name (`#readout`, `.drop`).
- The JavaScript finds it by that name (`$("readout")`).

So to follow one thing across the file, Ctrl+F its name.

> **Tip:** press **Alt+Z** so long lines wrap. Use **Ctrl+K** then **Ctrl+0** to fold everything into one line per section, then click the little arrows to open just the part you want.

---

## Part 1: Looks (CSS), lines 11 – 590

| Lines | What | Search words |
|---|---|---|
| 12 – 75 | **The basic look.** Default (Dark) colours, page width, buttons, boxes. The colours at the top (`--bg`, `--text`, `--accent`…) are used everywhere below. | `:root { --bg` |
| 76 – 134 | **The printed report.** One landscape page: graph on the left, Filter I.D. and data boxes on the right. Only used when printing. | `@media print {` |
| 135 – 256 | **Layout of the screen.** The graph and its side column, the tabs, the Modify tab's side panel, the readout bar under the graph. | `.plotwrap` |
| 257 – 308 | **Light theme** (the grey "LabVIEW" look). Windows 95 and Mac start from it. | `data-theme=light` |
| 309 – 357 | **Classic theme.** | `data-theme=classic` |
| 359 – 390 | **Windows 95 theme.** | `---- Windows 95` |
| 391 – 421 | **Mac theme.** | `---- Mac` |
| 422 – 447 | **Retro theme** (green terminal). | `---- Retro` |
| 448 – 483 | **Sci-fi theme** (black-and-white poster, cut corners). | `---- Sci-fi` |
| 484 – 520 | **Control panel theme** (teal, coral and cream keys). | `---- Control panel` |
| 522 – 539 | **Image to Text tab** and **Picture to Curve** looks. | `---- Image to Text` |
| 540 – 565 | **The self-playing demo** (the fake mouse pointer and captions). | `the self-playing demo` |
| 566 – 577 | **Film Wizard theme** (only inside the Thin Film Suite). | `---- Film Wizard` |
| 578 – 589 | **Christmas and Hanukkah themes.** | `data-fest=xmas` |

**To change a colour:** find the theme's line that starts with `:root[data-theme=...]`. The `--bg`, `--panel`, `--text` and `--accent` values there set most of that theme's colours. In VS Code you can click the little coloured squares to pick a new colour.

---

## Part 2: The page (HTML), lines 592 – 1100

| Lines | What | Search words |
|---|---|---|
| 594 | **Top bar:** the Andover logo, Home link and Settings button. (A very long line: the logo picture is stored right inside it.) | `class="pagehead"` |
| 598 – 603 | **Start of the main card**, plus the logo and date that only show on the printed report. | `id="printHead"` |
| 604 – 655 | **The graph area:** Y limits on the left, the graph itself (`<canvas id="cv">`), X limits and the readout bar underneath, and the side column. | `class="plotrow"` |
| 656 – 667 | **The tab buttons** (Data, Modify, Ranges, Draw, Specs, Export, Image to Text, Play, Reference, Tips). | `class="tabs"` |
| 669 – 701 | **Modify tab** (shift and smooth). | `data-tab="modify"` |
| 702 – 780 | **Data tab** (Open a CSV, Overlay, Clear). The **Picture to Curve** section is inside it, around line 712. | `data-tab="data"` |
| 781 – 817 | **Reference tab** (substrates, atmosphere, your saved scans). | `data-tab="library"` |
| 818 – 839 | **Ranges tab.** | `data-tab="ranges"` |
| 840 – 883 | **Draw tab** (pen, shapes, text). | `data-tab="draw"` |
| 884 – 930 | **Specs tab** (PASS / FAIL limits). | `data-tab="specs"` |
| 931 – 937 | **Export tab.** | `data-tab="export"` |
| 938 – 974 | **Image to Text tab.** | `data-tab="ocr"` |
| 975 – 995 | **Tips tab**, including the keyboard shortcut list. | `data-tab="tips"` |
| 663 – 710 | **Play tab** (the hidden fun tab). It sits beside the graph, right after Modify's Shift and Smooth boxes. | `id="playside"` |
| 1037 – 1100 | **Side column and report boxes:** Filter I.D., Filter Data, notes. | `id="sideCol"` |
| 1102 | **Reference data** for the Reference tab (substrate numbers). One huge line. | `id="libdata"` |
| 1103 – 1264 | **Sample scan:** the demo data behind "try the sample". | `id="sampledata"` |

**To change a button's words:** Ctrl+F the words you see on screen (for example `Open a CSV`). That lands on the button's line in this part.

---

## Part 3: What it does (JavaScript), lines 1265 – 5125

The code is split into numbered chapters. Each one starts with a line like `// ---------- 4. DRAW THE GRAPH ----------`. To jump to a chapter, Ctrl+F its number and name.

| Lines | Chapter | What it does |
|---|---|---|
| 1265 – 1277 | (setup) | Grabs the graph and sets up shared names used everywhere. |
| 1278 | **1. READ THE FILE** | Opens a CSV and works out which numbers are the data. |
| 1366 | **2. CHOOSE X AND Y** | Picks the wavelength and %T / %R columns, and the T, R or O.D. options. |
| 1489 | **3. FORMATTING AND AXIS TICKS** | How numbers are shown (decimals, units) and where the tick marks go. |
| 1522 | **3b. EDGE POINTS** | Finds the 50% and 5% points on a filter's edges. |
| 1546 | **3c. SPECIFICATIONS** | Spec limits (a wavelength range plus a T or R limit). |
| 1741 | (pasted graphs) | Lining up a pasted picture of a graph with the axes. |
| 1956 | **4. DRAW THE GRAPH** | Draws everything on the graph: grid, curves, notes, the hover line. The biggest and most important chapter. |
| 2316 | **3d. FILTER TYPES** | Tells Bandpass, Longpass, Shortpass, AR and Notch apart. |
| 2380 | **3e. REPORT DATA** | The numbers beside the graph and on the printed report (C W/L, B/W, Peak T%…). |
| 2568 | **5. MIN / MAX / AVERAGE** | The numbers for each range you drag. |
| 2649 | **5c. ANNOTATIONS** | Notes on the graph: adding, dragging, the right-click menu, auto-stacking, the odometer roll-up. |
| 2899 | **6. DRAG TO SELECT, HOVER TO READ** | Mouse on the graph: dragging ranges, hovering to read values. |
| 3014 | **5b. MODIFY TAB** | Shift and smooth, including the "Shift it" totals. Its last lines (around 3100) hold the **F** key (data flag) and **X** key (free cursor). |
| 3120 | **6a. TABS** | Switching tabs. |
| 3157 | **6a. ICONS** | The little 16 × 16 pictures on tabs and buttons. |
| 3208 | **6b. DRAW TAB** | Pen, highlighter, lines, arrows, boxes, circles, text, eraser. |
| 3454 | **6c. SPECS ON THE GRAPH** | Drawing the PASS / FAIL lines and labels. |
| 3495 | **6b. MOUSE WHEEL** | Scrolling in a number box to nudge it. |
| 3517 | **7. SAVING** | Save as a picture or a CSV. |
| 3548 | **8. PRINTING** | Building the printed report, including the "Graph only" style. The logo's green-ball animation is here too. |
| 3795 | **9. LOADING** | Opening files by button, drag-and-drop or paste. |
| 3832 | **9b. FIND SCANS IN A FOLDER** | Searching a folder of scans by type and edge. |
| 3945 – 4471 | **9c / 9d. PLAY TAB** | Noise, vibrate, bend, falling cards, equalizer, screensavers, AI gibberish, Death metal. |
| 4472 | **10. LIBRARY** | The Reference tab: substrates, atmosphere, saved scans. |
| 4530 | **10b. IMAGE TO TEXT** | Reading text out of a screenshot. |
| 4627 | **10c. PICTURE TO SCAN** | Turning a picture of a graph back into numbers (Picture to Curve). |
| 4991 | **11. DEMO** | The self-playing tour (▶ Watch the demo). |

---

## Handy search words

| You want to find… | Ctrl+F |
|---|---|
| A theme's colours | `data-theme=retro` (or another theme name) |
| A tab's buttons | `data-tab="export"` (or another tab name) |
| What a button does | Its `id`, for example `trShow`, then look for `$("trShow")` in Part 3 |
| Keyboard shortcuts | `keydown` |
| The printed report's look | `@media print` |
| The update notes on the home page | They're in **index.html**, not here: search `"plot.html": [` |

You don't have to find things yourself, though. You can always just tell Claude "make the Settings button bigger" or "explain what chapter 4 does", and it will find the right lines.
