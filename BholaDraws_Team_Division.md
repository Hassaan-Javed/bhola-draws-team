# BholaDraws — Team Workload & File Division

This document divides the entire **BholaDraws** codebase across **3 team members** (**Hassaan**, **Hadiya**, and **Amna**), while **Rayan** is excluded from file ownership and delivers only a brief closing conclusion.

### Division Strategy
- **Hassaan (Core & Complex Engineering):** Owns all base classes, Qt Graphics View plumbing, memory-ownership invariants, transform/rotation math, the scanline flood-fill algorithm, hybrid rasterization/crop commands, build setup, and automated tests.
- **Hadiya (Vector Shapes, Drawing Tools & Clipboard):** Owns the concrete shapes (`Line`, `Rect`, `Ellipse`, `Polygon`, `Image`), simple factories, vector drawing tools, clipboard (`Cut/Copy/Paste/Duplicate`), and the four straightforward item undo commands (`Add`, `Delete`, `StyleChange`, `TextEdit`). Every file follows the same clean, repetitive pattern—easy to understand and explain without heavy C++ internals.
- **Amna (UI, Viewport, Painting/Crop Tools & File I/O):** Owns the visible user-facing side of the app—the main window, menus, sidebar buttons, color picker, zoom view, New Canvas popup, Brush, Eraser, Crop selection overlay, and PNG/JPEG Open & Export. Highly visual and intuitive to demonstrate.
- **Rayan (Brief Conclusion Only):** No source files assigned. Closes the presentation with a concise summary tying everything together.

---

## At-a-Glance Summary

| Member | Role | Assigned Units | Focus Area |
| :--- | :--- | :--- | :--- |
| **Hassaan** | Core Lead & Complex Logic | 15 units (26 files) | Base classes (`CanvasItem`, `Tool`, `PixelTool`), `CanvasScene`, `RasterLayerItem`, `TextItem`, `SelectTool`, `FloodFillTool`, complex undo commands (`Transform`, `Rasterize`, `RasterEdit`, `Crop`), `CMakeLists.txt`, `main.cpp`, tests |
| **Hadiya** | Shapes, Vector Tools & Clipboard | 15 units (30 files) | `LineItem`, `RectItem`, `EllipseItem`, `PolygonItem`, `ImageItem`, `ShapeFactory`, `ShapeDrawTool`, `PolygonTool`, `TextTool`, `ToolFactory`, `ClipboardManager`, `Add/Delete/Style/TextEdit` commands |
| **Amna** | UI, Painting Tools & File I/O | 7 units (14 files) | `MainWindow`, `NewCanvasDialog`, `CanvasView`, `BrushTool`, `EraserTool`, `CropTool`, `ImageExporter` |
| **Rayan** | Conclusion | 0 files (Excluded) | Brief closing wrap-up (architecture value, OOP takeaways, test results, future scope) |

*(Every single file in `CMakeLists.txt`, `src/`, and `tests/` is assigned to exactly one of the 3 members above—70 files total, zero overlap, zero omissions.)*

---

## Part 1 — Hassaan (Most Technically Challenging & Syntactical Base Work)

### Assigned Files (26 files)

| Category | File(s) | Why It Belongs Here |
| :--- | :--- | :--- |
| **Build & Entry** | `CMakeLists.txt` | Multi-target CMake (`BholaDrawsCore` static lib, `BholaDraws` app, `BholaDrawsTests`), `AUTOMOC`, Qt 6 linkage |
| **Build & Entry** | `src/main.cpp` | `QApplication` initialization and Qt event loop (`app.exec()`) |
| **Core Engine** | `src/core/CanvasScene.h` / `.cpp` | Fixed artboard (`1280×720`), `drawBackground`/`drawForeground`, signals/slots, polymorphic `Tool*` event routing, text-edit interception, `renderFlattenedArtboard()` |
| **Core Engine** | `src/core/RasterLayerItem.h` / `.cpp` | Base raster `QImage` (`Format_ARGB32_Premultiplied`, `z = -1000`), dirty-rect `applyPatch()` with `CompositionMode_Source` |
| **Base Item** | `src/items/CanvasItem.h` / `.cpp` | Abstract base class (`QGraphicsItem`), pure virtual contract (`clone`, `setGeometry`, `localGeometry`, `paintContent`), `boundingRect()` expansion, `prepareGeometryChange()`, `itemChange()`, 8 resize handles + rotation handle hit-testing |
| **Complex Item** | `src/items/TextItem.h` / `.cpp` | Composition with private `EditableTextChild : public QGraphicsTextItem` (avoiding diamond inheritance), focus-out/`Esc` lifecycle, dynamic document bounds |
| **Base Tool** | `src/tools/Tool.h` | Pure virtual Strategy interface & `ToolType` enum |
| **Complex Tool** | `src/tools/SelectTool.h` / `.cpp` | Handle-priority hit-testing, `QTransform::inverted()` anchor-pinned rotated resizing, `atan2` rotation with `Shift` 15° snap, multi-item move/nudge |
| **Base Pixel Tool** | `src/tools/PixelTool.h` / `.cpp` | Template Method enforcing `hasVectorItems()` check, modal rasterization warning, and atomic `QUndoStack::beginMacro/endMacro` |
| **Algorithm Tool** | `src/tools/FloodFillTool.h` / `.cpp` | Iterative scanline flood-fill over raw premultiplied `QRgb*` scanlines with dirty bounding-box tracking |
| **Complex Commands** | `src/commands/TransformItemCommand.h` / `.cpp` | `ItemTransformState` (`pos`, `geometry`, `rotation`) undo/redo |
| **Complex Commands** | `src/commands/RasterizeCanvasCommand.h` / `.cpp` | Flattens scene onto `RasterLayerItem`, detaches & owns all `CanvasItem*`s for lossless undo without memory leaks or double-frees |
| **Complex Commands** | `src/commands/RasterEditCommand.h` / `.cpp` | Memory-efficient before/after dirty-rect `QImage` patch undo/redo |
| **Complex Commands** | `src/commands/CropCanvasCommand.h` / `.cpp` | Crops `QImage`, resizes artboard, offsets kept vector items, detaches & owns out-of-bounds items for undo |
| **Testing** | `tests/TestBholaDraws.cpp` | Full 15-test headless `QtTest` suite verifying all acceptance criteria |

### Key Technical Points for Hassaan to Highlight
1. **Why Hybrid Vector + Raster?** Vector items sit above `RasterLayerItem` (`z = -1000`) and stay editable until a pixel tool triggers `PixelTool::ensureRasterized()`, which warns the user and wraps `RasterizeCanvasCommand` + `RasterEditCommand` inside a single `QUndoStack` macro so one `Ctrl+Z` restores everything.
2. **Strict Memory Ownership Rule:** Every `CanvasItem*` is owned by *either* `CanvasScene` (when on screen) *or* a `QUndoCommand` (`m_ownsItem == true`, when undone/deleted/rasterized)—guaranteeing zero leaks and zero double-frees.
3. **Rotated Resize Math:** `SelectTool` transforms mouse positions back into the item's initial local coordinates (`m_origSceneTransform.inverted()`) and pins the opposite corner/edge anchor in scene space so resizing a 45°-rotated shape never drifts.
4. **Zero `switch(tool)` in `CanvasScene`:** Strategy pattern (`Tool*`) + Polymorphism (`CanvasItem*`) keep the core decoupled and Open/Closed.

---

## Part 2 — Hadiya (Vector Shapes, Drawing Tools, Clipboard & Basic Commands)

### Assigned Files (30 files — small, clean, repetitive pattern-based files)

| Group | File(s) | Plain-English Explanation (What It Does) |
| :--- | :--- | :--- |
| **Shapes & Images** | `src/items/LineItem.h` / `.cpp` | Draws a straight line between two points (ignores fill color; adds extra click padding so thin lines are easy to select) |
| **Shapes & Images** | `src/items/RectItem.h` / `.cpp` | Draws a rectangle with stroke color, thickness, and optional fill color |
| **Shapes & Images** | `src/items/EllipseItem.h` / `.cpp` | Draws a circle or oval using the active stroke and fill style |
| **Shapes & Images** | `src/items/PolygonItem.h` / `.cpp` | Draws any multi-sided closed shape (triangle, pentagon, custom polygon) and scales smoothly when resized |
| **Shapes & Images** | `src/items/ImageItem.h` / `.cpp` | Displays an imported PNG/JPEG photo on the canvas so it can be moved, resized, and rotated just like a shape (ignores stroke/fill styling) |
| **Shape Factory** | `src/items/ShapeFactory.h` / `.cpp` | A helper that takes a shape type (`Line`, `Rect`, `Ellipse`, `Polygon`, `Text`) and creates the matching object |
| **Drawing Tools** | `src/tools/ShapeDrawTool.h` / `.cpp` | Lets the user click and drag to draw Lines, Rectangles, and Ellipses with a live preview (holding `Shift` snaps to a perfect square, circle, or 45° line) |
| **Drawing Tools** | `src/tools/PolygonTool.h` / `.cpp` | Lets the user click point-by-point to build a polygon, showing dashed preview lines; double-click, `Enter`, or clicking the first point finishes it, and `Esc` cancels |
| **Drawing Tools** | `src/tools/TextTool.h` / `.cpp` | Click empty space to type new text directly on the canvas, or click existing text to edit it |
| **Tool Factory** | `src/tools/ToolFactory.h` / `.cpp` | A helper that takes the selected tool from the toolbar and creates the matching tool object |
| **Clipboard** | `src/core/ClipboardManager.h` / `.cpp` | Handles **Cut (`Ctrl+X`)**, **Copy (`Ctrl+C`)**, **Paste (`Ctrl+V`)**, and **Duplicate (`Ctrl+D`)** by calling `clone()` on any item and shifting pasted copies by `+15, +15` pixels so they don't stack invisibly |
| **Basic Commands** | `src/commands/AddItemCommand.h` / `.cpp` | Adds a newly drawn/pasted item on Redo and removes it on Undo |
| **Basic Commands** | `src/commands/DeleteItemCommand.h` / `.cpp` | Removes selected item(s) on Redo and brings them back on Undo |
| **Basic Commands** | `src/commands/StyleChangeCommand.h` / `.cpp` | Switches an item between its old style and new style (color/thickness/font size) on Undo/Redo |
| **Basic Commands** | `src/commands/TextEditCommand.h` / `.cpp` | Switches a text box between its old text and edited text on Undo/Redo |

### Easy Speaking Points for Hadiya
- *"All our shapes—Line, Rectangle, Ellipse, Polygon, and even imported Images—inherit from Hassaan's `CanvasItem` base class. Each shape only has to define two simple things: how to draw itself (`paintContent`) and how to copy itself (`clone`)."*
- *"Instead of repeating drag-and-drop drawing code three times, `ShapeDrawTool` handles Line, Rectangle, and Ellipse in one place, including holding `Shift` for perfect squares and circles."*
- *"Because every item knows how to `clone()` itself, `ClipboardManager` can Cut, Copy, Paste, and Duplicate **any** shape, text, or image using the exact same code—and it automatically offsets each paste by 15 pixels so you can see the new copy."*
- *"Whenever you add, delete, recolor, or edit text, we wrap it in a simple Undo Command (`AddItemCommand`, `DeleteItemCommand`, `StyleChangeCommand`, `TextEditCommand`) so `Ctrl+Z` and `Ctrl+Y` always work reliably."*

### Quick Q&A Cheat Sheet for Hadiya
- **Q: What is `ShapeFactory` / `ToolFactory`?**
  *A: A Factory Pattern helper—instead of scattering `new RectItem()` everywhere, we ask the factory for the shape or tool by name.*
- **Q: What happens if you change Fill Color while an `ImageItem` is selected?**
  *A: `ImageItem` overrides `supportsStyle()` to `false` and ignores `setStyle()`, so changing colors never breaks an imported photo.*
- **Q: How does `PolygonTool` cancel if you make a mistake?**
  *A: Pressing `Esc` or right-clicking clears the temporary preview points without adding anything to the canvas.*

---

## Part 3 — Amna (User Interface, Viewport, Brush/Eraser/Crop & File I/O)

### Assigned Files (14 files — visual, user-facing, easy to demo)

| Group | File(s) | Plain-English Explanation (What It Does) |
| :--- | :--- | :--- |
| **Main Window & UI** | `src/ui/MainWindow.h` / `.cpp` | Builds the entire desktop interface: **File / Edit / View menus**, the **left tool sidebar** with custom-drawn icons and keyboard shortcuts (`V, L, R, E, P, T, B, X, G, C`), the **top style bar** (Stroke Color picker, Fill Color picker, No Fill toggle, quick color palette swatches, Thickness `1–50 px`, Font Size `8–144 pt`, and Apply/Cancel Crop buttons), and the **bottom status bar** (mouse X/Y, canvas size, zoom %) |
| **New Canvas Popup** | `src/ui/NewCanvasDialog.h` / `.cpp` | The dialog window opened by **File → New Canvas** (`Ctrl+N`) where the user picks custom width & height or quick presets (`HD 1280×720`, `Full HD 1920×1080`, `Square 1000×1000`, `Classic 800×600`) |
| **Canvas Viewport** | `src/core/CanvasView.h` / `.cpp` | The scrollable, zoomable camera looking at the artboard; enables smooth anti-aliased rendering, handles `Ctrl + Mouse Wheel` zoom (`10%–800%`), Fit-to-Window (`Ctrl+F`), Reset Zoom (`Ctrl+0`), and updates the mouse cursor to match the active tool |
| **Freehand Brush** | `src/tools/BrushTool.h` / `.cpp` | Draws smooth round freehand strokes directly onto the raster image using the chosen Stroke Color and Line Thickness, recording only the touched area for Undo/Redo |
| **Eraser** | `src/tools/EraserTool.h` / `.cpp` | Inherits directly from `BrushTool` and simply paints with white (the artboard background color) using the active thickness—showing clean OOP reuse in just a few lines! |
| **Crop Tool** | `src/tools/CropTool.h` / `.cpp` | Lets the user drag a selection rectangle on the artboard (darkening the area outside the crop box) and confirm with `Enter` or the **Apply Crop** button (or `Esc` to cancel) |
| **Open & Export Files** | `src/io/ImageExporter.h` / `.cpp` | Loads `.png`/`.jpg`/`.jpeg` images into the canvas (auto-scaling oversized images proportionally to fit inside the artboard) and exports the exact fixed artboard bounds as a clean flattened `.png` or `.jpeg` file |

### Easy Speaking Points for Amna
- *"My part covers everything the user sees, clicks, paints, crops, and saves. `MainWindow` builds the menus, the left tool sidebar with exclusive radio-style buttons (`QActionGroup`), and the top style bar."*
- *"For colors, clicking **Stroke** or **Fill** opens Qt's built-in color dialog (`QColorDialog`), and we also provide quick one-click color swatches plus a **No Fill** toggle for transparent shapes. Changing any color or thickness updates both the currently selected shape live and sets the default for new shapes."*
- *"In `CanvasView`, users can zoom smoothly with `Ctrl + Scroll` or fit the whole artboard to the window (`Ctrl+F`), while the status bar constantly shows live cursor coordinates, canvas dimensions, and zoom percentage."*
- *"For pixel editing, `BrushTool` draws smooth anti-aliased strokes, and `EraserTool` reuses `BrushTool` by simply switching the color to white. `CropTool` lets users visually frame a new canvas size, and `ImageExporter` handles opening PNG/JPEG images and exporting the final flattened artwork."*

### Quick Q&A Cheat Sheet for Amna
- **Q: Why don't single-letter shortcuts like `B` (Brush) or `Delete` break typing inside a Text box?**
  *A: `MainWindow::onTextEditingChanged()` listens to the scene and temporarily disables tool/edit shortcuts while you are typing text, then re-enables them when you finish.*
- **Q: Where do the sidebar tool icons come from?**
  *A: `MainWindow::makeToolIcon()` draws them cleanly in code using `QPainter`, so the app never breaks from missing icon image files.*
- **Q: When exporting an image, do selection boxes or crop borders show up in the saved PNG/JPEG?**
  *A: No—`ImageExporter::exportArtboard()` asks the scene to temporarily clear selections and hide tool overlays before rendering the exact artboard rectangle.*

---

## Part 4 — Rayan (Brief Conclusion Only — Excluded from File Division)

Rayan does **not** own any source files. After Hassaan, Hadiya, and Amna finish, Rayan delivers a concise **1–2 minute conclusion** wrapping up the project.

### Brief Conclusion Talking Points for Rayan
1. **How All Three Parts Come Together:**
   - **Hassaan's core engine** provides the polymorphic foundation, hybrid vector-to-raster transition, transform math, and leak-free undo history.
   - **Hadiya's shapes, vector tools, and clipboard** plug directly into that foundation using OOP inheritance, factories, and cloning.
   - **Amna's UI, painting tools, crop overlay, and exporter** turn the engine into a clean, familiar MS Paint–inspired desktop experience.
2. **Design Quality (OOP & SOLID):**
   - Clean application of **Strategy** (`Tool`), **Command** (`QUndoCommand`), **Factory** (`ShapeFactory`/`ToolFactory`), **Prototype** (`clone()`), and **Template Method** (`PixelTool`) means adding a new shape, color, or tool takes minimal isolated edits without touching the core scene.
3. **Verification & Reliability:**
   - The entire codebase compiles cleanly in C++17 / Qt 6 with zero warnings, and all **15/15 automated QtTest cases** pass—verifying vector drawing, rotated resizing, clipboard operations, undoable rasterization, flood fill, undoable cropping, and PNG/JPEG export.
4. **Closing Line / Future Scope:**
   - BholaDraws v1.0 meets every requirement in the PRD cleanly and predictably, while its modular architecture makes future additions (such as custom `.bhola` project files, multi-layer panels, or new shapes like stars and arrows) straightforward to plug in.

---

## Suggested Presentation Flow

1. **Hassaan (~4–5 min):** Introduce BholaDraws, walk through the architecture, base classes (`CanvasItem`, `Tool`, `PixelTool`), `CanvasScene`, rotated-resize math, flood fill, and undo/memory-ownership invariants.
2. **Hadiya (~3–4 min):** Present the vector shapes & `ImageItem`, factories, vector drawing tools (`Line`, `Rect`, `Ellipse`, `Polygon`, `Text`), `ClipboardManager` (`Cut/Copy/Paste/Duplicate`), and basic item undo commands.
3. **Amna (~3–4 min):** Demo the UI (`MainWindow` sidebar, menus, color picker, swatches, `NewCanvasDialog`), `CanvasView` zoom, `BrushTool` / `EraserTool` / `CropTool`, and PNG/JPEG Open & Export.
4. **Rayan (~1–2 min):** Deliver the brief conclusion summarizing OOP architecture, test verification (15/15 passing), and future extensibility.
