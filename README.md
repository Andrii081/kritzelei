# Kritzelei v47 — Doodles / Каракули / Kritzelei

**Free handwriting notebook for iPad** — write with Apple Pencil or a simple stylus. Works offline, no account, no ads, 15 languages.

👉 **Open the app: https://andrii081.github.io/kritzelei/**

## Install on iPad
1. Open the link above in **Safari**.
2. Tap **Share** → **Add to Home Screen** → **Add**.
3. Start Kritzelei once from the new icon while you are online. After that it also works offline.

## New in v15
- Insert short **⅓ A4** notes sections between original PDF pages using the insertion controls or page overview.
- Notes sections grow by ⅓ A4 when writing reaches the penultimate grid/ruled line. Supports Apple Pencil and text; saved automatically.
- Built-in palette has 72 swatches, HSL sliders, HEX entry, and an optional native picker. Works on iPad without relying on Safari opening a hidden input.
- Inserts preserve page order in exports and backups.

## Update v16 — iPad stylus calculator fix
- The calculator now detects Apple Pencil contacts directly, including fast repeated taps on numbers, operators, cursor arrows and history.
- Prevents duplicate inputs from a synthetic click following a Pencil contact. Finger, mouse and keyboard input remain supported.
- Includes all v15 improvements: insert short grid sheets between PDF pages, auto-grow by 1/3 A4 and custom color palette.

## Update v17 — automatic handwriting and technical drawing (optional)
- Select **Pen** → tick **Auto: writing / drawing** to enable geometry recognition on pen lift. Recognizes clearly drawn long straight lines, arcs, circles, rectangles, triangles and certain polylines; small, ambiguous or letter-like strokes remain handwriting.
- Uncheck **Auto** to get exactly the v16 pen behavior (including the existing optional hold-to-straighten control).
- The switch persists on the same device. It is **off by default** to preserve current workflows and existing documents.
- Recognition is geometric, not AI handwriting OCR. Small or ambiguous shapes may need the dedicated Line / Shapes tools; use Undo if a mark is misclassified.
- All existing v15-v16 fixes are retained.

## What's new in v19
- **Single-stroke line correction:** one deliberate long pen stroke can become a straight editable line immediately upon lifting Pencil; no zigzag or holding necessary.
- **Scratch-to-erase:** with Smart Ink enabled, rapidly scrub back and forth over EXISTING handwriting several times in one uninterrupted gesture. The affected ink is erased without changing tools; Undo restores it. Ordinary crosses, triangles and gestures over blank paper are not deleted. The PDF page background is protected.
- **Localized title:** visible brand, browser tab, iPad app-title metadata and install manifests adapt to the chosen one of 15 languages. Note: an already-installed iPad Home Screen icon label is controlled by iPadOS and may need reinstallation to change; don't delete an app without first saving a backup.
- **New app icon:** paper with a lively ink flourish and a pen; same icon for all 15 languages.

## Features
- Notebooks with folders and search; paper: grid, lined, dots, graph paper, isometric, Cornell, blank
- **Endless page** that grows while you write — or classic A4 pages, your choice for every notebook
- **Document scanner**: finds the edges of the sheet automatically, straightens the perspective, removes the background and fits the page to A4 (colour, black & white or original)
- **Exact drawing**: line, arrow, dimension and shape ends stick to the grid lines and their corners (a mark shows it), lengths round to whole millimetres — switch off „Snap“ for any odd size
- **Dimensions as in technical drawing**: tap a line for its length with extension lines, drag from line to line for their true distance, angular dimensions between two lines; type a new value and the second line moves or turns
- **Updates itself**: a new version is fetched as soon as the app comes back to the screen; the version number is shown under „…“
- **Photo and scan buttons also take PDF and GoodNotes files** — their pages go in right after the page you are on
- **QR codes** on photos and scans are recognised automatically: open the link, copy it or insert it as text
- **Calculator** that stays open while you write (sin/cos/tan in degrees, roots, powers, history); tap any number or sign in the line to correct just that one
- **Opens GoodNotes files** (.goodnotes): pages and PDF worksheets are imported in the right order (handwriting from GoodNotes is not transferred yet)
- Fountain pen (pressure-sensitive), ballpoint, highlighter, eraser (whole strokes or parts)
- Ruler line with exact length (cm) and angle; protractor to measure existing angles
- Tap a line to change length, angle and colour; press and drag to move it; horizontal and vertical lines snap to the grid
- Perfect shapes: hold the pen at the end of a stroke to get a straight line, circle, rectangle or arc; shapes and dimension lines
- Lasso: move, scale, recolour, copy and delete
- Text boxes, photos, page overview with bookmarks
- Import PDF and write on it; export the notebook as PDF
- Backup and restore of all notebooks
- Languages: English, Deutsch, Русский, Українська, Polski, Türkçe, Español, Français, Italiano, Português, Nederlands, العربية, 中文, 日本語, 한국어

## Your data
Your notebooks are stored **only on your device** (in the browser storage of Safari). Nothing is uploaded anywhere.
Use **Save backup** from time to time, so you keep a copy if the device or browser data is lost.

## Price
Kritzelei is **free at least until the end of 2028**. Later versions may offer additional paid features.
Saving backups and exporting your notes as PDF will always stay free.

## License
Kritzelei is licensed under the **[PolyForm Noncommercial License 1.0.0](LICENSE.md)**:
free for personal and other non-commercial use. Commercial use needs written permission from the author — please contact me via GitHub.

Required Notice: Copyright 2026 Andrii Manoilo (https://github.com/Andrii081)

Included libraries (PDF.js, jsPDF) keep their own open-source licenses, see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## Author
Idea, concept and development: **Andrii Manoilo**, built with the help of AI.


## v19: Experimental multilingual calligraphy

- The Pen toolbar has an optional **Beautiful handwriting / Calligraphy** checkbox (off by default). It is independent of Auto line/shape mode.
- After a pause of 1.45 seconds, a *multi-stroke* group is locally recognized with Tesseract.js (selected language determines the model). Only high-confidence readings (80%+) are automatically replaced by a handwritten-style text object. Undo immediately restores ink.
- To handle a single letter, Chinese character, Arabic glyph, or an uncertain reading, use **Lasso → Beautify selected handwriting** and review/edit the proposed text before replacing.
- The first use of a given language requires internet to download the Tesseract.js engine and that language model; later uses may work from the browser cache. Recognition occurs on the iPad; images of handwriting are not sent to an OCR server. The OCR libraries are requested from jsDelivr; language models come from the Tesseract language-data CDN.
- Supported recognition language codes: en, de, uk, ru, pl, tr, es, fr, it, pt, nl, ar, zh (Simplified), ja, ko. Recognition quality varies greatly by language/handwriting and is **not guaranteed**: Tesseract is primarily OCR for printed text, not professional Pencil handwriting recognition.
- Calligraphic display uses Caveat for Latin/Cyrillic, Aref Ruqaa Ink for Arabic, Ma Shan Zheng for Chinese, Yuji Syuku for Japanese, and Nanum Pen Script for Korean. Fonts are requested from Google Fonts on demand; fallback fonts apply if offline.
- The notebook and its PDF/export structure remain identical to v18. No changes are made to existing notes until the new feature is enabled.


## v20 — safer handwriting and individual letters

- Fixed the disappearing-letter problem: **scratch erase now has its own switch, OFF by default**, independent of geometry recognition. Scribble erasing requires at least seven deliberate quick alternating passes over existing ink; it cannot run when calligraphy mode is enabled. Note that if both features are enabled, handwriting protection takes priority.
- In Calligraphy mode the pen stays in handwriting mode, even if Auto geometry was enabled, to avoid silently converting parts of letters into technical shapes. A small, bounded smoothing filter removes jitter without changing stroke topology or deleting strokes.
- OCR now analyzes **spatially separate letter/character groups** using Tesseract single-character mode (PSM 10), not entire words. Each securely recognized character is positioned independently where it was written. Only very confident readings (93%+) change automatically. Uncertain characters remain as gently smoothed hand ink.
- Lasso → Beautify selected handwriting opens a per-character review. Characters are separated by spaces; use `□` to keep an individual handwritten glyph. Corrections are applied only to validated single characters. Undo restores every replaced stroke.
- **Limitations:** joined cursive letters or multiple connected characters cannot be segmented reliably without a specialized handwriting AI. For those, the app keeps original handwriting and merely smooths strokes. Tesseract.js is primarily printed-text OCR, so actual iPad handwriting recognition remains experimental and may rarely convert letters. The first OCR model download requires internet.
- Previous PDFs, colored ink, calculators, icon and language-specific names remain unchanged.

## Update v21 — restored automatic drawing + smooth handwriting
- Pencil geometry recognition and calligraphy can now be enabled together. Every deliberate straight stroke is recognized without a hold gesture; near-horizontal and near-vertical strokes are snapped onto the sheet's grid lines. Two or three common-origin long axes are labeled X/Y/Z and placed on the grid.
- Reworked deliberate scratch erase: multiple fast back-and-forth passes over pre-existing ink delete the touched strokes, with Undo, and can coexist with handwriting recognition. The separate scratch-erase switch remains available.
- Each newly written glyph is modestly smoothed immediately. Individual high-confidence OCR letters use the true handwritten Google Fonts **Bad Script** face (Latin/Cyrillic) rather than a generic print font. Other writing remains ink. Font and OCR language models download from the web when needed.
- External font use: Bad Script is distributed by Google Fonts under the SIL Open Font License 1.1, see https://github.com/google/fonts/tree/main/ofl/badscript ; no font binary is redistributed inside this package.
- Actual iPad/Apple Pencil recognition still needs device testing.

## v22 — numbers, pen weight, genuine crosses and cursive face

- The optional handwriting OCR accepts **single digits 0–9** as well as characters; low-confidence symbols get a restricted numeric pass. A standalone closed oval is inherently ambiguous among 0/O/О; it stays as ink instead of being incorrectly replaced by D. In an existing numeric sequence, an oval is treated as 0. The manual lasso review can correct ambiguous readings.
- Recognized calligraphy uses a connected handwriting typeface **Pacifico** for Latin and Cyrillic, and stores the original **inkW** to draw a colored outline preserving the chosen pen thickness. Other scripts use the existing writing fonts. The first font load needs an internet connection.
- The X/Y system now recognizes **two intersecting pen lines**, not only shared endpoints. It snaps the cross's origin to the actual grid and preserves negative and positive halves. Additional Z support remains available.
- Geometry metadata now survives closing and reopening the notebook.
- OCR is still Tesseract, which is **not a reliable handwriting-recognition engine**; ambiguous or low-confidence readings are deliberately left untouched. Never expect universal or perfect conversion.


## v23 — long arrowheaded axes, erasable calligraphy, improved numerals

- **Normal eraser now removes recognized calligraphy** (`t: "x"`) as a complete editable character, with both "Whole" and "Partial" eraser modes. The undo button restores erased characters. Imported image/PDF backgrounds remain protected.
- **Large, hand-drawn X/Y coordinate crosses** are found from the two dominant intersecting stroke shafts, including rough Pencil traces with small arrowheads at the ends. A minimum long-stroke length and a real crossing help avoid converting ordinary handwriting into axes. The result is redrawn with tidy arrowheads, X/Y labels and exact graph-paper alignment. Arrow-tool strokes can also be recognized. A subsequent diagonal from the common origin can become Z.
- **Digits 0–9** receive an additional digit-restricted OCR vote even when general OCR proposes a letter. Accepted digits use the handwritten **Caveat** display font rather than a regular printed numeral. Visible ink weight and selected pen color are retained. To avoid replacing O/О/D incorrectly, ambiguous standalone ovals remain handwriting unless numeric context exists.
- **Irregular ink** receives stronger bounded smoothing, keeping sharp corners, original strokes, color and pressure. Uncertain recognition never deletes the original glyph. For an ambiguous character, select it with Lasso → Beautify selected handwriting and correct the result before replacing.
- Supports the previous features for multi-page PDF notes, ⅓ A4 inserts, stylus calculator, color palette, natural handwriting and local backups.

**Important:** Tesseract OCR remains a printed-text OCR engine, not a high-accuracy handwriting model. It is unable to guarantee reading badly formed letters/digits. The recognizer and bundled tests verify processing rules but not every user's handwriting. Test on the actual iPad/Apple Pencil and keep backup copies. Initial use of the OCR engine and font resources requires internet.

## Update v25 — numbered X/Y coordinates and deliberate scratch erasing

- X/Y axes now show **numbered ticks for every grid cell**, initially 1, 2, 3, etc., with negative values on the other halves.
- **Hold a number for about half a second** to enter a positive step (e.g. 50); labels become 50, 100, 150... while every grid cell stays one tick. Both axes of the same cross update; the step persists in backups and PDF exports. Existing v23 coordinate crosses are upgraded on opening.
- All **automatic handwriting OCR / character substitution has been disabled and its controls removed**. Original handwriting is left as ink. Previously transformed calligraphy objects remain visible and erasable.
- The optional scribble-to-erase gesture requires a **single continuous stroke completed in at most one second** that intersects pre-existing ink at **four distinct points**. Only strokes with actual geometric intersections are erased, not nearby strokes within a broad area. One undo restores the erased objects. Independent drawing strokes cannot combine into an erasing gesture.
- Grid axes and handwritten strokes remain editable using the existing tools.


## Kritzelei v26 — 3D axes and dense scratch erase
- Draw X and Y as before, then add a diagonal through the same origin (around 45° / 135°): a Z axis appears, snapped to the 5-mm grid. It supports both pen and a handwritten arrowhead.
- Z gets numbered tick marks; long-press a number on X, Y, or Z to update the numerical scale for that entire three-axis group. Each Z tick travels by one grid cell in both horizontal and vertical directions.
- Scratch erasing also recognizes compact, repeated heavy scribbling (up to 2.4 s) using direct contact with ink; separate strokes never combine, and distant neighbors are not erased. Erasing still cannot modify original PDF backgrounds.
- This is geometric gesture recognition, not arbitrary drawing/handwriting understanding. Use Undo if a fast mark was unintentionally interpreted as an erase gesture.


## v26 — ось Z слева
- Третья ось Z теперь всегда выходит из центра влево по диагонали под 45° (с сохранением направления вверх/вниз от движения пера).
- Если провести диагональ вправо, после распознавания она автоматически отразится влево.
- Уже сохранённые оси Z, направленные вправо, корректируются при открытии блокнота; оси X/Y, шкала и записи не меняются.
- Все остальные функции v25 сохранены.


## v30 — automatic equals sign
- Two separate short, approximately horizontal pen strokes are recognized as `=` whether or not Smart Ink is enabled. Draw the second within about 30 seconds of the first, in the same color and nearby.
- Recognition uses the original Pencil path rather than the already-snapped smart line. The completed symbol has equal-length parallel strokes, centered between graph-paper lines (inside a 5-mm square, or a major square on millimeter paper).
- Stroke width/color are preserved; both bars are real ink saved with the notebook, included in PDF export, erasable, and restored together with a single Undo of the recognition.
- This uses geometric pattern recognition, not OCR. It deliberately excludes long coordinate axes. If the pair is very curved, far apart or not parallel, it stays as written.

## v31 — short strokes stay freehand
- On a standard squared page, **one cell is 5 mm**. The automatic line-straightening and paper-grid attraction work only for strokes **strictly longer than two cells (10 mm)**. At 10 mm or less, the original pen path is kept.
- The ruler's **Line** tool remains a straight-line tool by design, but its start/end points are not magnetically snapped or angle-rounded while the line is two cells or shorter. Explicit numeric length/angle settings still apply.
- The threshold follows the current sheet: one tiny mm-grid square is 1 mm; ruled paper uses its line spacing. Existing notes are not rewritten.
- The purposeful `=` recognizer is unchanged: it can still form a neat mathematical equals sign from two short bars or a compact single-stroke gesture. Coordinate axes, scratch erase, smart selection, PDF and calculators remain.


## v32 — selection loop disappears, clipboard between notebooks
- **Circle to select (pen):** the loop you draw around an area is only a gesture. As soon as you copy, cut, delete, duplicate, recolour or move the selection, the loop is removed from the page too. One Undo brings the content and the loop back together. If you tap somewhere else without doing anything, the circle stays as a normal drawing.
- **Copy** now also closes the selection.
- **Clipboard between notebooks:** copy or cut in one notebook, open another notebook or PDF and paste there. The content lands in the middle of what is on screen (not at the old coordinates, where it could end up outside the sheet) and is scaled down if it would not fit on a fixed PDF sheet.
- **Paste button** is in the Lasso options as before and now also appears in the Pen options while the clipboard holds something.
- The clipboard survives a reload of the app, and a picture on the clipboard is not deleted together with its notebook.


## v33 — copy, cut and move pieces of a PDF page
- Circle any area of a **PDF or scanned page** with the **Lasso**: printed text, formulas, tables or pictures inside the loop are selected, cut exactly along the loop.
- **Copy** puts the piece on the clipboard; paste it anywhere, also in another notebook. White paper becomes see-through, so on a squared page only the content shows.
- **Cut**, **Delete** or dragging the selection lifts the piece off the page and leaves white paper behind. **Duplicate** makes a copy beside it. One Undo restores the page.
- If the loop also contains your own handwriting, only the handwriting is selected (so moving notes never damages the PDF). Tap **+ PDF** in the selection menu to take the printed content under it as well.


## v34 — long-press menu, pen loop on PDF, adjustable area
- **Long press** anywhere on the sheet opens a menu right there: a finger held still about 0.6 s, the stylus held still 2 s. On an empty spot: **Paste** (exactly at that spot) and **Select page**. On ink, a picture or a selection: **Copy, Cut, Duplicate, Delete** and Paste.
- A loop drawn with the **pen** on a PDF or scanned page now selects that piece of the PDF as well (the Lasso still works too). If you just tap elsewhere, the circle stays as your drawing.
- The selected PDF area shows **12 points on its outline**. Drag any point to shape exactly the area you want; the piece is cut again along the new outline.
- A selection can be dragged with the pen as well, not only with the Lasso.


## v35 — your own axis labels
- **Tap the axis letter** (X, Y or Z) and type any other letter or caption, e.g. `t, s` or `F in N`.
- New checkbox **Numbers on axes** in the Pen options. Ticked: numbers as before (hold a number to change the step). Unticked: the ticks stay without numbers; **tap next to any tick** and type a caption that appears only at that tick (an empty field removes it).
- Names and captions are saved with the notebook, in backups and in the PDF export; Undo works.


## v36 — fixes
- **Moving coordinate axes:** when axes are selected and dragged (or scaled), their numbers and captions now move with them. After moving, the origin lands on a grid line.
- **Long press is more reliable:** stylus held still **1 s**, finger **0.6 s**. A blue ring grows around the tip while you hold; when it is full the menu opens. On iPad the finger is now also tracked through touch events.


## v37 — no empty space before inserted PDFs
- In endless notebooks the writing page used to keep growing while you scrolled, so an inserted PDF could end up far below your last line. Now a writing page that has other pages after it is only as long as its content plus 15 mm; the extra empty paper stays only on the very last page.
- Existing notebooks with such empty stretches are tidied automatically when they are opened.


## v38 — documents always go to the end
- PDF, GoodNotes files and scans are always added at the **end of the notebook**, right after the last page with your writing or the last inserted document, no matter which page is on screen. Empty pages at the end stay after them, and the view jumps to the inserted pages.


## v39 — letters are not mistaken for a selection
- Writing letters with loops (a, o, e …) on a PDF page sometimes opened the selection menu and showed small circles (the outline points). Now a pen loop selects only when it is clearly a selecting circle: at least 16 mm in one direction and 8 mm in the other, (almost) closed, and not drawn right after writing nearby (pause of at least 0.7 s).


## v40 — clean axis ends, extending arrows
- Coordinate axes no longer get a tick under the arrowhead or a tick "cap" at the other end.
- **Extending:** draw a straight line on from the tip of an axis or of an arrow, in the same direction (pen or line tool). The axis / arrow becomes one longer line and the arrowhead moves to the new end. An axis can also be extended at its other end; axis ends land on the grid. One Undo takes it back.


## v41 — typing with the keyboard
- Text tool (**T**): new button **⌨ Keyboard** in its options. It opens a text box on the page you are looking at (below your last writing, otherwise at the top of the visible part) and brings up the on-screen keyboard. Enter starts a new line; tap outside to finish.
- If you tap the page with the stylus, iPadOS shows Scribble instead of the keyboard - then tap the box with your finger or use the Keyboard button (a one-time hint explains this).


## v42 — formatted typed text
- Text tool (**T**) options: **font** (Rubik, Helvetica, Avenir, Georgia, Times, Courier, Noteworthy, Caveat), **size** in pt (8–72), **colour**, **Regular / Semibold / Bold**, **Italic**, **Underline**, **align** left / centre / right.
- The format applies to the whole text box being typed (live, the keyboard stays open) and to every new box. Tapping an existing text loads its format into the bar; changes are saved and can be undone.

## v43 — moving across pages
- The on-screen keyboard for typed text stays open while scrolling; it only closes via the keyboard button.
- The text box has a ✥ grip and can be dragged, also onto other pages; existing text can be dragged with the T tool.
- Lasso selections can be dragged across pages (grid → PDF → grid) with auto-scroll; one undo restores everything.

## v44 — smart ink removed
- The pen option "Auto: writing / drawing" and its functions (auto straightening on pen lift, automatic X/Y/Z axis recognition) are removed; the pen always behaves as with that option off.

## v45 — axis recognition switch
- Automatic X/Y/Z axis recognition is back with its own pen option "Recognize axes" (on by default, saved).

## v46 — search
- Magnifier in the top bar: finds typed text and the text of inserted PDF pages (marks on the pages, ▲ ▼, counter).
- PDF text is stored when a PDF is inserted; for older PDF pages use "Load PDF text" in the search row and pick the same PDF.

## v47 — safer scratch erasing
- Underlines / strike-throughs (once or there-and-back) never erase; a stroke is erased only when the scribble crosses it at 2 different places in 2 different passes.
