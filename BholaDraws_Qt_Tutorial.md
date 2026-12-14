# BholaDraws — Complete Qt 6 & C++17 Beginner's Guide and Codebase Walkthrough

Welcome! If you already know C++ (classes, inheritance, `virtual` functions, `std::unique_ptr`, pointers) and are brand new to **Qt** and **Qt Creator**, this guide will teach you both:

1. **How Qt works** and how to create a Qt Widgets desktop app from scratch in **Qt Creator**.
2. **How BholaDraws works from top to bottom** — every module, base class, subclass, canvas mechanism, clipboard, undo/redo command, sidebar tool button, color picker, and how to extend the app with new colors and tools.

---

## Table of Contents

1. [Part 1 — Qt Fundamentals for C++ Developers & Getting Started in Qt Creator](#part-1--qt-fundamentals-for-c-developers--getting-started-in-qt-creator)
2. [Part 2 — Big-Picture Architecture & Overview of All Base Classes](#part-2--big-picture-architecture--overview-of-all-base-classes)
3. [Part 3 — The Canvas (`CanvasView`, `CanvasScene`, and `RasterLayerItem`)](#part-3--the-canvas-canvasview-canvasscene-and-rasterlayeritem)
4. [Part 4 — Shapes & Canvas Items (`src/items/`)](#part-4--shapes--canvas-items-srcitems)
5. [Part 5 — Clipboard & Polymorphic Cloning (`ClipboardManager`)](#part-5--clipboard--polymorphic-cloning-clipboardmanager)
6. [Part 6 — The Undo/Redo Command System (`src/commands/`)](#part-6--the-undoredo-command-system-srccommands)
7. [Part 7 — Tools & User Interaction (`src/tools/`)](#part-7--tools--user-interaction-srctools)
8. [Part 8 — UI Layer: Sidebar Tools, Menus, Color Picker, & File I/O (`src/ui/`, `src/io/`)](#part-8--ui-layer-sidebar-tools-menus-color-picker--file-io-srcui-srcio)
9. [Part 9 — Practical Extension Recipes (Add a Color & Add a New Tool)](#part-9--practical-extension-recipes-add-a-color--add-a-new-tool)
10. [Part 10 — Building, Running, and Testing in Qt Creator & Terminal](#part-10--building-running-and-testing-in-qt-creator--terminal)

---

## Part 1 — Qt Fundamentals for C++ Developers & Getting Started in Qt Creator

### 1.1 How a Qt Application Runs vs. a Standard Console C++ Program

In normal console C++, `main()` runs top to bottom and exits when it reaches `return 0;`.

In a desktop GUI application, the program cannot exit after creating the window—it has to sit and wait for the user to move the mouse, click buttons, type on the keyboard, resize the window, or ask the OS to repaint.

Look at `src/main.cpp` in BholaDraws:

```cpp
#include "ui/MainWindow.h"

#include <QApplication>

int main(int argc, char* argv[])
{
    QApplication app(argc, argv);
    app.setApplicationName(QStringLiteral("BholaDraws"));
    app.setApplicationVersion(QStringLiteral("1.0"));

    MainWindow window;
    window.show();
    return app.exec();
}
```

Here is what happens line by line:

1. **`QApplication app(argc, argv);`** — Initializes Qt's GUI subsystem (display connection, fonts, styles, clipboard, event queue). Every Qt Widgets app must create **exactly one** `QApplication` before creating any `QWidget`.
2. **`MainWindow window;`** — Constructs our main window (menus, side toolbars, canvas view, scene, status bar) in memory. It is invisible until `show()` is called.
3. **`window.show();`** — Tells the operating system to display the window on screen.
4. **`return app.exec();`** — Starts **Qt's Event Loop**. Your program stays inside `app.exec()` until the user closes the last window (or calls `QApplication::quit()`). While inside `app.exec()`, Qt continuously pulls OS events (mouse press, mouse move, key press, timer, paint request) and dispatches them to the appropriate `QWidget` or `QGraphicsScene`.

> **Mental Model:** You never write `while (running) { pollMouse(); }`. Qt owns that loop inside `app.exec()`, and your classes override event handlers (like `mousePressEvent`) or connect **signals** to **slots**.

---

### 1.2 The Five Qt Concepts You Must Know

#### 1. `QObject` and the Parent–Child Memory Tree
In standard C++, if you write `new Foo()`, you must remember to `delete` it.
In Qt, most classes (`QWidget`, `QMainWindow`, `QGraphicsScene`, `QUndoStack`, `QAction`, `QToolBar`) inherit from `QObject`. Every `QObject` constructor takes an optional `parent` pointer:

```cpp
m_scene = new CanvasScene(this);   // 'this' (MainWindow) is the parent
m_view  = new CanvasView(m_scene, this);
```

When a parent `QObject` is destroyed, **Qt automatically deletes all of its children**. That is why `MainWindow` has `~MainWindow() override = default;` and does **not** manually `delete m_scene` or `m_view` or `m_strokeColorBtn`!

*(Important exception: `QGraphicsItem` is NOT a `QObject` — it has its own `QGraphicsItem* parent` and `QGraphicsScene` ownership rules, which we will examine carefully in Part 4 and Part 6.)*

#### 2. `Q_OBJECT` and MOC (Meta-Object Compiler)
Whenever a `QObject` subclass defines custom `signals:` or `slots:`, you place the `Q_OBJECT` macro at the top of the class:

```cpp
class CanvasScene : public QGraphicsScene {
    Q_OBJECT
public:
    ...
signals:
    void activeToolChanged(ToolType type);
```

Standard C++ does not have `signals:` or `slots:` keywords. When CMake runs with `set(CMAKE_AUTOMOC ON)`, Qt's **Meta-Object Compiler (`moc`)** automatically scans headers containing `Q_OBJECT` and generates extra C++ glue code (`moc_CanvasScene.cpp`) that compiles alongside your code.

#### 3. Signals and Slots (`connect`)
Signals and slots are Qt's type-safe Observer pattern. Objects emit signals when something happens, without knowing who is listening:

```cpp
// In MainWindow::setupConnections():
connect(m_scene, &CanvasScene::activeToolChanged,
        this,    &MainWindow::onActiveToolChanged);
```

You can also connect a signal directly to a C++ lambda:

```cpp
connect(m_view, &CanvasView::zoomChanged, this, [this](qreal factor) {
    m_zoomLabel->setText(QStringLiteral("%1%").arg(qRound(factor * 100.0)));
});
```

#### 4. Value Types vs. Heap Objects
Unlike `QWidget`s (which are heap-allocated with parents), Qt's data types are lightweight value types you pass by value or `const&`:
- **`QString`**: UTF-16 string (`QStringLiteral("...")` avoids runtime conversion overhead).
- **`QPointF` / `QPoint`**: 2D coordinates (`qreal` floating point vs. `int` pixels).
- **`QRectF` / `QRect`**: Rectangles (`x, y, width, height`).
- **`QSizeF` / `QSize`**: Width and height.
- **`QColor`**: RGBA color (`Qt::black`, `Qt::transparent`, `QColor(220, 38, 38)`).
- **`QImage`**: CPU-side pixel buffer (`Format_ARGB32_Premultiplied`) where you can read/write individual pixels (`scanLine()`, `pixelColor()`, `setPixelColor()`) or draw onto with `QPainter`.
- **`QPixmap`**: Display-optimized image (used for `ImageItem` and toolbar `QIcon`s).
- **`QPainter`**: The 2D brush/pen drawing engine used inside `paint()` or on a `QImage`/`QPixmap`.

#### 5. `QGraphicsView` / `QGraphicsScene` / `QGraphicsItem`
Instead of painting everything manually onto a single flat `QWidget::paintEvent`, Qt includes a 2D retained-mode engine called the **Graphics View Framework**:
- **`QGraphicsScene`** = The 2D world holding items and managing coordinates, hit-testing, and selection.
- **`QGraphicsItem`** = An individual object inside the world (a rectangle, line, text box, image, or raster layer).
- **`QGraphicsView`** = A camera/viewport widget showing part (or zoomed view) of the scene inside `MainWindow`.

---

### 1.3 Creating a New Qt Widgets CMake Project in Qt Creator

If you were building BholaDraws from scratch using **Qt Creator**:

1. Open **Qt Creator** → **File → New File or Project...**
2. Select **Application (Qt) → Qt Widgets Application** → **Choose...**
3. Enter Project Name: `BholaDraws`, choose a folder, click **Next**.
4. **Build System**: Choose **CMake** (not qmake) → **Next**.
5. **Class Information**: Keep Base class `QMainWindow`, Class name `MainWindow` (you can uncheck *Generate form* if building the UI in C++ like BholaDraws does, or delete `mainwindow.ui` later).
6. **Kit Selection**: Choose your **Qt 6 Desktop** kit (e.g., `Desktop Qt 6.x GCC/MSVC`) → **Finish**.

Qt Creator gives you a minimal `CMakeLists.txt`, `main.cpp`, and `MainWindow`. To grow it into BholaDraws's clean modular structure, organize `src/` into subdirectories (`core`, `items`, `tools`, `commands`, `io`, `ui`) and structure `CMakeLists.txt` with three targets:

```cmake
cmake_minimum_required(VERSION 3.16)
project(BholaDraws VERSION 1.0.0 LANGUAGES CXX)

set(CMAKE_AUTOUIC ON)
set(CMAKE_AUTOMOC ON)   # Runs Qt's moc for Q_OBJECT classes
set(CMAKE_AUTORCC ON)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(QT NAMES Qt6 Qt5 REQUIRED COMPONENTS Widgets)
find_package(Qt${QT_VERSION_MAJOR} REQUIRED COMPONENTS Widgets)

# 1. Static library containing all application logic & UI
add_library(BholaDrawsCore STATIC ${CORE_SOURCES})
target_include_directories(BholaDrawsCore PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/src)
target_link_libraries(BholaDrawsCore PUBLIC Qt${QT_VERSION_MAJOR}::Widgets)

# 2. The desktop executable
qt_add_executable(BholaDraws MANUAL_FINALIZATION src/main.cpp)
target_link_libraries(BholaDraws PRIVATE BholaDrawsCore)
qt_finalize_executable(BholaDraws)

# 3. Automated unit/integration tests using Qt Test
enable_testing()
find_package(Qt${QT_VERSION_MAJOR} COMPONENTS Test QUIET)
if(Qt${QT_VERSION_MAJOR}Test_FOUND)
    add_executable(BholaDrawsTests tests/TestBholaDraws.cpp)
    target_link_libraries(BholaDrawsTests PRIVATE BholaDrawsCore Qt${QT_VERSION_MAJOR}::Test)
    add_test(NAME BholaDrawsTests COMMAND BholaDrawsTests)
    set_tests_properties(BholaDrawsTests PROPERTIES ENVIRONMENT "QT_QPA_PLATFORM=offscreen")
endif()
```

Why put almost everything into a static library `BholaDrawsCore`? Because then **both** the real app (`BholaDraws`) and the test suite (`BholaDrawsTests`) link against the exact same compiled code without compiling `.cpp` files twice!

### 1.4 The Minimum Code Required to Get the App Running

Before adding shapes or brushes, the minimal working skeleton consists of just 4 pieces:
1. `src/main.cpp` creates `QApplication`, constructs `MainWindow`, calls `show()`, and enters `app.exec()`.
2. `MainWindow` creates `m_scene = new CanvasScene(this)` and `m_view = new CanvasView(m_scene, this)`, and sets `setCentralWidget(m_view);`.
3. `CanvasScene` creates the `QUndoStack`, sets the `m_artboardRect` (`0, 0, 1280, 720`), adds `RasterLayerItem` at `z = -1000`, and paints the gray outer background + white sheet.
4. `CanvasView` displays the scene inside `MainWindow` with antialiasing.

Once those four pieces compile and run, you have a centered white artboard in a desktop window, and every additional feature plugs cleanly into this skeleton.

---

## Part 2 — Big-Picture Architecture & Overview of All Base Classes

### 2.1 High-Level Architecture

```text
+-----------------------------------------------------------------------+
|                        MainWindow (src/ui/)                           |
|  MenuBar | Left ToolBar (Tools) | Top StyleBar (Colors/Width/Font)    |
|                              StatusBar                                |
+-----------------------------------+-----------------------------------+
                                    | signals / slots & direct calls
                                    v
+-----------------------------------------------------------------------+
|                       CanvasView (src/core/)                          |
|  QGraphicsView viewport, Ctrl+Wheel zoom, cursor updates              |
+-----------------------------------+-----------------------------------+
                                    | displays
                                    v
+-----------------------------------------------------------------------+
|                      CanvasScene (src/core/)                          |
|  - Fixed artboard QRectF (default 1280x720)                           |
|  - Base RasterLayerItem (zValue = -1000)                              |
|  - Polymorphic CanvasItem* children (zValue >= 1)                     |
|  - Owns QUndoStack* & ClipboardManager                                |
|  - Delegates mouse/key events to active std::unique_ptr<Tool>         |
+-------------------+--------------------------------+------------------+
                    |                                |
                    v                                v
+---------------------------------------+ +-----------------------------+
|       Tool Hierarchy (src/tools/)     | |  QUndoCommands (src/commands)|
|  Tool (Strategy base)                 | |  - AddItemCommand           |
|   |- SelectTool                       | |  - DeleteItemCommand        |
|   |- ShapeDrawTool (Line/Rect/Ellipse)| |  - TransformItemCommand     |
|   |- PolygonTool                      | |  - StyleChangeCommand       |
|   |- TextTool                         | |  - TextEditCommand          |
|   |- CropTool                         | |  - RasterizeCanvasCommand   |
|   `- PixelTool (Template Method)      | |  - RasterEditCommand        |
|       |- BrushTool                    | |  - CropCanvasCommand        |
|       |- EraserTool                   | +-----------------------------+
|       `- FloodFillTool                |
+---------------------------------------+
```

### 2.2 Folder / Module Map

| Folder | Responsibility | Key Files |
| :--- | :--- | :--- |
| `src/core/` | Scene, View, base raster image, internal clipboard | `CanvasScene`, `CanvasView`, `RasterLayerItem`, `ClipboardManager` |
| `src/items/` | All vector/text/image canvas objects + factory | `CanvasItem`, `LineItem`, `RectItem`, `EllipseItem`, `PolygonItem`, `TextItem`, `ImageItem`, `ShapeFactory` |
| `src/tools/` | User interaction modes (mouse & keyboard) + factory | `Tool`, `SelectTool`, `ShapeDrawTool`, `PolygonTool`, `TextTool`, `PixelTool`, `BrushTool`, `EraserTool`, `FloodFillTool`, `CropTool`, `ToolFactory` |
| `src/commands/` | Reversible state mutations pushed to `QUndoStack` | `AddItemCommand`, `DeleteItemCommand`, `TransformItemCommand`, `StyleChangeCommand`, `TextEditCommand`, `RasterizeCanvasCommand`, `RasterEditCommand`, `CropCanvasCommand` |
| `src/io/` | Loading & flattened PNG/JPEG export | `ImageExporter` |
| `src/ui/` | Main window, toolbars, color pickers, dialogs | `MainWindow`, `NewCanvasDialog` |

### 2.3 Overview of All Base Classes & OOP Patterns

| Base Class | Inherits From | Design Pattern | Purpose |
| :--- | :--- | :--- | :--- |
| **`CanvasItem`** (`src/items/CanvasItem.h`) | `QGraphicsItem` | **Prototype** (`clone()`) & **Template Method** (`paint()` calls `paintContent()`) | Common contract for every selectable/movable/resizable/rotatable object (`LineItem`, `RectItem`, `EllipseItem`, `PolygonItem`, `TextItem`, `ImageItem`). |
| **`Tool`** (`src/tools/Tool.h`) | *(pure C++ interface)* | **Strategy** | Encapsulates mouse & keyboard interaction for the active mode. `CanvasScene` holds a `Tool*` instead of a giant `switch` statement. |
| **`ShapeDrawTool`** (`src/tools/ShapeDrawTool.h`) | `Tool` | **Shared Base Class** | Implements click-drag-release creation & `Shift` constraints once for `LineTool`, `RectTool`, and `EllipseTool`. |
| **`PixelTool`** (`src/tools/PixelTool.h`) | `Tool` | **Template Method** | Checks `hasVectorItems()`, shows the rasterization warning, and wraps flattening + pixel edit inside a `QUndoStack` macro before calling `onPixelPress/Move/Release`. |
| **`QUndoCommand`** (Qt built-in) | *(Qt class)* | **Command** | Every mutation (`Add`, `Delete`, `Transform`, `StyleChange`, `TextEdit`, `Rasterize`, `RasterEdit`, `Crop`) implements `undo()` and `redo()`. |
| **`ShapeFactory` / `ToolFactory`** | *(static factories)* | **Factory** | Instantiates concrete items/tools from `ShapeType` / `ToolType` enums. |

---

## Part 3 — The Canvas (`CanvasView`, `CanvasScene`, and `RasterLayerItem`)

### 3.1 `CanvasView` (`src/core/CanvasView.h/.cpp`)

`CanvasView` subclasses `QGraphicsView`. Think of it as the **camera** looking at `CanvasScene`:

- **Constructor setup:**
  - `setRenderHint(QPainter::Antialiasing, true);` — Smooth vector edges.
  - `setRenderHint(QPainter::SmoothPixmapTransform, true);` — Smooth image scaling.
  - `setViewportUpdateMode(QGraphicsView::FullViewportUpdate);` — Prevents partial-repaint artifacts when selection handles or temporary overlays move.
  - `setTransformationAnchor(QGraphicsView::AnchorUnderMouse);` — Zooming keeps whatever is under the mouse cursor stationary.
  - `setMouseTracking(true);` — Sends `mouseMoveEvent` even when no mouse button is held down (needed so `SelectTool` can change hover cursors over resize handles and status bar coordinates update continuously).
  - Connects `CanvasScene::toolCursorChanged` to `viewport()->setCursor(cursor)`.
- **Zooming:**
  - `wheelEvent(QWheelEvent* event)` checks `event->modifiers() & Qt::ControlModifier`. If `Ctrl` is held while scrolling, it calls `zoomIn()` (`* 1.25`) or `zoomOut()` (` / 1.25`); otherwise it lets `QGraphicsView::wheelEvent` scroll normally.
  - `applyZoom(qreal newFactor)` clamps zoom between `0.1` (10%) and `8.0` (800%), sets `setTransform(QTransform::fromScale(m_zoomFactor, m_zoomFactor))`, and emits `zoomChanged(m_zoomFactor)`.
  - `fitArtboard()` uses Qt's `fitInView(target, Qt::KeepAspectRatio)` and reads back `transform().m11()` to update `m_zoomFactor`.

### 3.2 `CanvasScene` (`src/core/CanvasScene.h/.cpp`)

`CanvasScene` is the **heart of the workspace**. It owns:
- `QRectF m_artboardRect` (default `0, 0, 1280, 720`)
- `QUndoStack* m_undoStack`
- `RasterLayerItem* m_rasterLayer`
- `ClipboardManager m_clipboard`
- `ItemStyle m_currentStyle`
- `std::unique_ptr<Tool> m_activeTool`
- `TextItem* m_editingTextItem` (tracks if user is currently typing inside a text box)

#### How the Fixed Artboard Visual Framing Works
`QGraphicsScene` has a very useful feature: three rendering stages from back to front:
1. `drawBackground(painter, rect)` — Runs **before** all items.
   `CanvasScene` fills the area with neutral gray (`QColor(208, 212, 218)`), draws a subtle translucent drop shadow offset by `(4, 4)`, and fills `m_artboardRect` with solid white.
2. Items (`paint()`):
   - `RasterLayerItem` at `zValue = -1000`
   - All `CanvasItem`s at `zValue >= 1`
3. `drawForeground(painter, rect)` — Runs **after** all items.
   `CanvasScene` computes `outer.subtracted(inner)` (everything outside `m_artboardRect`) and paints a semi-transparent gray scrim `QColor(208, 212, 218, 155)` plus a 1px dark border around `m_artboardRect`. That way, if a shape extends off the edge of the artboard, you can still dimly see and select it, while clearly seeing where the exportable sheet ends!

#### Clean Rendering for Rasterization & Export (`renderFlattenedArtboard`)
When exporting to PNG/JPEG or flattening vectors during rasterization, we do **not** want selection boxes, resize handles, gray scrims, drop shadows, or crop/polygon overlays baked into the pixels:

1. `renderFlattenedArtboard(bool hideOverlays)` creates a white `QImage` of size `m_artboardRect.size()`.
2. Saves and clears selection (`item->setSelected(false)`).
3. Temporarily hides any top-level scene overlay items (items that are neither `m_rasterLayer` nor a `CanvasItem`).
4. Sets `m_renderingCleanArtboard = true` (telling `drawBackground`/`drawForeground` to skip gray borders/scrims).
5. Calls `QGraphicsScene::render(&painter, targetRect, m_artboardRect)`.
6. Restores overlays and selection.

#### Polymorphic Event Delegation
Notice `CanvasScene` has **zero** `if (tool == BRUSH) ... else if (tool == RECT)` logic! Every mouse/key method simply checks if inline text editing is active, and otherwise forwards to `m_activeTool`:

```cpp
void CanvasScene::mousePressEvent(QGraphicsSceneMouseEvent* event)
{
    if (m_editingTextItem) {
        const QPointF localPt = m_editingTextItem->mapFromScene(event->scenePos());
        if (m_editingTextItem->localGeometry().contains(localPt)) {
            QGraphicsScene::mousePressEvent(event); // Let QGraphicsTextItem handle cursor click
            return;
        }
        finishTextEditing(); // Clicked outside text box -> commit text
        if (m_activeToolType != ToolType::Select) {
            event->accept();
            return;
        }
    }

    if (m_activeTool) {
        m_activeTool->mousePress(this, event);
    }
}
```

### 3.3 `RasterLayerItem` (`src/core/RasterLayerItem.h/.cpp`)

`RasterLayerItem` is a `QGraphicsItem` sitting permanently behind all vector items (`setZValue(-1000.0)`), with `ItemIsSelectable = false`.

- It holds `QImage m_image` in `QImage::Format_ARGB32_Premultiplied` (fast native format for `QPainter` and `QRgb` pixel loops).
- `resizeAndClear(size, Qt::white)` allocates a blank white sheet for `newCanvas()`.
- `applyPatch(const QRect& rect, const QImage& patch)` draws a rectangular pixel patch using `QPainter::CompositionMode_Source` (exact pixel replacement, even for transparency/white) and calls `update(QRectF(target))`. That is how `RasterEditCommand` updates only the dirty bounding box of a brush stroke or flood fill on undo/redo!

---

## Part 4 — Shapes & Canvas Items (`src/items/`)

### 4.1 `CanvasItem` Base Class (`src/items/CanvasItem.h/.cpp`)

Every vector shape, text box, and imported image inherits from `CanvasItem : public QGraphicsItem`.

#### Common Style Struct
```cpp
struct ItemStyle {
    QColor strokeColor = Qt::black;
    QColor fillColor = Qt::transparent;
    int strokeWidth = 2;
    int fontSize = 18;
};
```

#### Local Coordinate Convention (Crucial!)
Every `CanvasItem` keeps its local coordinates normalized to `QRectF(0, 0, width, height)`:
- **Position in the scene** is stored in `QGraphicsItem::pos()` (the item's top-left in scene coordinates when unrotated).
- **Size** is stored in `localGeometry()` (`QRectF(0, 0, w, h)`).
- **Rotation** is stored in `QGraphicsItem::rotation()` around `transformOriginPoint()`, which `setGeometry()` always updates to `m_rect.center()`.

Why is this convention so clean? Because rotating, moving, resizing, cloning, undoing, and redoing all work identically across lines, rectangles, ellipses, polygons, text, and images!

#### The Pure Virtual Contract
```cpp
virtual std::unique_ptr<CanvasItem> clone() const = 0;
virtual void setGeometry(const QRectF& rect) = 0;
virtual QRectF localGeometry() const = 0;
virtual void paintContent(QPainter* painter) const = 0;
```

And virtual style hooks:
```cpp
virtual void setStyle(const ItemStyle& style);
virtual bool supportsStyle() const { return true; }
virtual bool supportsFill() const { return true; }
```

#### Selection Handles & Bounding Rectangles
In Qt Graphics View, **every `QGraphicsItem` must accurately report `boundingRect()`**—Qt uses it to know which pixels to repaint when an item moves or changes.
If you draw outside `boundingRect()`, Qt leaves graphical "ghost trails" on screen!
Also, whenever your geometry or selection state changes `boundingRect()`, you **must** call `prepareGeometryChange()` before mutating dimensions.

Look at how `CanvasItem` handles both rules automatically:
- `boundingRect()` pads `localGeometry()` by `strokeWidth * 0.5 + 4.0`, and when `isSelected()` is `true`, expands further (`adjusted(-12.0, -(kRotateHandleOffset + 14.0), 12.0, 12.0)`) to cover all 8 square resize handles + the rotation handle `24 px` above top-center.
- `itemChange(ItemSelectedHasChanged, value)` calls `prepareGeometryChange()` whenever the item is selected or deselected so the handle area repaints cleanly.
- `paint()` calls `paintContent(painter)`, and if `isSelected()`, calls `paintSelectionHandles(painter)` (using `pen.setCosmetic(true)` so the dashed blue selection outline and 8×8 handles always stay crisp 1px screen width even when zoomed in!).
- `hitTestHandle(const QPointF& localPos)` checks the Rotate handle first (`<= 8 px` distance), then the 8 resize handles (`<= 7 px` radius).

*(Note: `CanvasItem` sets `ItemIsSelectable | ItemSendsGeometryChanges`, intentionally **omitting** `ItemIsMovable` because `SelectTool` handles dragging itself so it can push `TransformItemCommand` onto the undo stack.)*

---

### 4.2 The Six Concrete `CanvasItem` Subclasses

#### 1. `LineItem` (`src/items/LineItem.h/.cpp`)
- A line can go top-left to bottom-right OR bottom-left to top-right, or be purely horizontal (`height == 0`).
- `LineItem` stores `m_rect` (`0, 0, w, h`) plus **normalized endpoints** `m_p1Norm`, `m_p2Norm` in `[0, 1] × [0, 1]` (using `0.5` along a zero-width/height axis).
- `setLineEndpoints(p1Scene, p2Scene)` computes the scene bounding box, sets `pos(minX, minY)` and `m_rect(0, 0, w, h)`, and normalizes `p1`, `p2`.
- Because `m_p1Norm`/`m_p2Norm` are normalized, resizing a `LineItem` with `setGeometry()` scales the line smoothly, and undoing with `setGeometry(oldRect)` restores it losslessly!
- `supportsFill()` returns `false`.
- `shape()` uses `QPainterPathStroker` with width `max(10.0, strokeWidth + 4.0)` so even a `1 px` thin line is easy to click with the mouse!

#### 2. `RectItem` (`src/items/RectItem.h/.cpp`)
- Stores `QRectF m_rect`.
- `paintContent()` sets `QPen` (if `strokeWidth > 0`) and `QBrush` (`m_style.fillColor` if `alpha() > 0`, otherwise `Qt::NoBrush`) and draws `painter->drawRect(m_rect)`.

#### 3. `EllipseItem` (`src/items/EllipseItem.h/.cpp`)
- Identical structure to `RectItem`, drawing `painter->drawEllipse(m_rect)` with `Qt::RoundCap` / `Qt::RoundJoin`.

#### 4. `PolygonItem` (`src/items/PolygonItem.h/.cpp`)
- Just like `LineItem`, `PolygonItem` stores `m_rect` and `m_normalizedPoints` (`QPolygonF` with coordinates in `[0, 1]`).
- `setPolygonPoints(scenePolygon)` sets `pos(bounds.topLeft())`, `m_rect(0, 0, bounds.width(), bounds.height())`, and normalizes every vertex.
- `polygon()` maps `m_normalizedPoints` back into `m_rect`.
- `shape()` returns the closed polygon if filled, or adds a `QPainterPathStroker` when unfilled so hollow polygons are easy to select on their edges too.

#### 5. `ImageItem` (`src/items/ImageItem.h/.cpp`)
- Wraps `QPixmap m_pixmap` (kept at full original resolution!) and `QRectF m_rect`.
- `paintContent()` draws `m_pixmap` scaled into `m_rect` with `Qt::SmoothPixmapTransform`.
- `supportsStyle()` returns `false`, and `setStyle()` is an intentional no-op so changing stroke/fill colors in the toolbar never corrupts an imported photo.

#### 6. `TextItem` (`src/items/TextItem.h/.cpp`)
- Qt already has `QGraphicsTextItem` with built-in rich cursor navigation, typing, word-wrapping, and backspace.
- Instead of using multiple inheritance (`class TextItem : public CanvasItem, public QGraphicsTextItem` — which causes the classic C++ `QGraphicsItem` diamond problem!), `TextItem` uses **composition**:
  - `TextItem` inherits `CanvasItem` and creates a private child item `EditableTextChild : public QGraphicsTextItem` parented to `this`.
  - When not editing, `EditableTextChild` has `Qt::NoTextInteraction` and `setAcceptedMouseButtons(Qt::NoButton)`, so mouse clicks fall straight through to `TextItem` for normal selection/dragging/resizing/rotating.
  - When `beginEditing(onFinished)` is called, `EditableTextChild` enables `Qt::TextEditorInteraction`, accepts mouse buttons, takes keyboard focus, and tells `CanvasScene::setEditingTextItem(this)`.
  - Pressing `Esc` or clicking outside (`focusOutEvent`) calls `endEditing()`, which disables text interaction, tightens `m_rect` via `syncBoundsToDocument()`, clears `CanvasScene::editingTextItem()`, and invokes `m_onEditFinished` (which either pushes `AddItemCommand` for a new text box, deletes it if empty, or pushes `TextEditCommand` if existing text changed).

#### 7. `ShapeFactory` (`src/items/ShapeFactory.h/.cpp`)
Maps `ShapeType` (`Line`, `Rect`, `Ellipse`, `Polygon`, `Text`) to `std::unique_ptr<CanvasItem>` so tools don't have to `#include` every concrete shape when creating previews.

---

## Part 5 — Clipboard & Polymorphic Cloning (`ClipboardManager`)

Look at `src/core/ClipboardManager.h/.cpp`. It implements **Cut**, **Copy**, **Paste**, and **Duplicate** without a single `dynamic_cast` to `RectItem` or `LineItem`!

How? Through the **Prototype Pattern** (`CanvasItem::clone()`):

- `ClipboardManager` holds `std::unique_ptr<CanvasItem> m_clipboardItem;` and `int m_pasteCount = 0;`.
- **`copy(scene)`**: Grabs the top selected `CanvasItem*`, stores `m_clipboardItem = item->clone()`, resets `m_pasteCount = 0`. Because `clone()` creates a brand-new heap copy, editing or deleting the original item on the canvas does **not** affect the clipboard!
- **`cut(scene)`**: Calls `copyItem()`, then pushes `new DeleteItemCommand(scene, {selected.last()}, "Cut Item")`.
- **`paste(scene)`**:
  1. Increments `++m_pasteCount`.
  2. Clones `m_clipboardItem->clone()` again (so you can paste multiple times!).
  3. Offsets its position by `(15.0 * m_pasteCount, 15.0 * m_pasteCount)` and assigns `scene->nextZValue()`.
  4. Pushes `new AddItemCommand(scene, std::move(cloned), "Paste Item")` and selects the pasted item.
- **`duplicate(scene)`**: Clones the selected item directly, offsets by `(15.0, 15.0)`, and pushes `AddItemCommand`.

---

## Part 6 — The Undo/Redo Command System (`src/commands/`)

### 6.1 How `QUndoStack` Works in Qt

Qt provides `QUndoStack` and `QUndoCommand` out of the box:
- When you call `undoStack->push(cmd)`, Qt **immediately calls `cmd->redo()`** to execute the action, then stores `cmd` on the stack.
- Calling `undoStack->undo()` (e.g., `Ctrl+Z`) calls `cmd->undo()` on the top command and moves the stack cursor back.
- Calling `undoStack->redo()` (e.g., `Ctrl+Y` / `Ctrl+Shift+Z`) calls `cmd->redo()` again.
- If the user performs a new action while back in history, `QUndoStack` automatically deletes the discarded "redo" commands.
- **Macros (`beginMacro` / `endMacro`)**: Groups multiple commands into **one atomic Undo/Redo step**. BholaDraws uses this when rasterizing + painting, multi-item nudging/moving, or styling multiple selected items.

### 6.2 The Strict Memory Ownership Invariant (Preventing Leaks & Double-Frees)

In C++ + `QGraphicsScene`, one classic bug is deleting a `CanvasItem*` twice (once in `~QGraphicsScene()` and once in `~AddItemCommand()`). BholaDraws enforces a rock-solid rule:

> **Every `CanvasItem*` is owned by EITHER `CanvasScene` (while currently added to the scene) OR a `QUndoCommand` (`m_ownsItem == true`, while currently removed from the scene) — never both.**

Look at `AddItemCommand`:
- Constructed with `std::unique_ptr<CanvasItem> item`: releases into `m_item`, `m_ownsItem = true`.
- `redo()`: calls `m_scene->addItem(m_item); m_ownsItem = false;` (now the scene owns it).
- `undo()`: calls `m_scene->removeItem(m_item); m_ownsItem = true;` (now the command owns it again).
- `~AddItemCommand()`: `if (m_ownsItem) delete m_item;`.

`DeleteItemCommand` is the exact mirror (`m_ownsItems = false` initially, `redo()` removes & sets `m_ownsItems = true`, `undo()` re-adds & sets `m_ownsItems = false`).

### 6.3 Summary of All 8 `QUndoCommand` Subclasses

| Command | Stored State | What `redo()` / `undo()` Does |
| :--- | :--- | :--- |
| `AddItemCommand` | `CanvasItem*`, `m_ownsItem` | `redo`: `addItem` / `undo`: `removeItem` |
| `DeleteItemCommand` | `QList<CanvasItem*>`, `m_ownsItems` | `redo`: `removeItem` / `undo`: `addItem` |
| `TransformItemCommand` | `ItemTransformState` (`pos`, `geometry`, `rotation`) before & after | Applies `after` on `redo`, `before` on `undo` |
| `StyleChangeCommand` | `ItemStyle` before & after | Calls `m_item->setStyle(...)` |
| `TextEditCommand` | `TextItem*`, text & geometry before & after | Calls `setText()` and `setGeometry()` |
| `RasterizeCanvasCommand` | `m_beforeImage`, `m_afterImage`, `QList<CanvasItem*> m_items`, `m_ownsItems` | `redo`: renders flattened image onto `RasterLayerItem` and removes all `m_items` / `undo`: restores `m_beforeImage` and re-adds all `m_items` |
| `RasterEditCommand` | `QRect m_dirtyRect`, `QImage m_beforePatch`, `QImage m_afterPatch` | Calls `rasterLayer()->applyPatch(m_dirtyRect, ...)` using only the changed pixel sub-rect |
| `CropCanvasCommand` | `m_cropRect`, `m_beforeArtboardRect`, `m_beforeImage`, `m_afterImage`, `m_keptItems`, `m_removedItems` | `redo`: crops raster image, updates `artboardRect`, shifts `m_keptItems` by `-cropRect.topLeft()`, removes `m_removedItems` / `undo`: restores original size, pixels, positions, and `m_removedItems` |

---

## Part 7 — Tools & User Interaction (`src/tools/`)

`Tool` (`src/tools/Tool.h`) is the Strategy interface:

```cpp
enum class ToolType {
    Select, Line, Rect, Ellipse, Polygon, Text, Brush, Eraser, FloodFill, Crop
};

class Tool {
public:
    virtual ~Tool() = default;
    virtual ToolType toolType() const = 0;
    virtual void onActivate(CanvasScene* scene) {}
    virtual void onDeactivate(CanvasScene* scene) {}
    virtual void mousePress(CanvasScene* scene, QGraphicsSceneMouseEvent* event) = 0;
    virtual void mouseMove(CanvasScene* scene, QGraphicsSceneMouseEvent* event) = 0;
    virtual void mouseRelease(CanvasScene* scene, QGraphicsSceneMouseEvent* event) = 0;
    virtual void mouseDoubleClick(CanvasScene* scene, QGraphicsSceneMouseEvent* event) {}
    virtual void keyPress(CanvasScene* scene, QKeyEvent* event) {}
    virtual QCursor cursor() const { return Qt::CrossCursor; }
};
```

### 7.1 `SelectTool` (`src/tools/SelectTool.h/.cpp`)
`SelectTool` has four internal states (`Mode::None`, `Move`, `Resize`, `Rotate`):

1. **Handle Priority on `mousePress`**: Checks `hitTestHandle()` on currently selected items *before* checking item bodies. That ensures the rotation handle sticking out 24 px above an item is always grabbable.
2. **Move**: Records original `ItemTransformState` for all selected items; drags by `scenePos - m_dragStartScenePos`; on release pushes `TransformItemCommand` (only if the position actually changed).
3. **Rotate**: Computes center in scene space (`item->mapToScene(geo.center())`), uses `qAtan2(dy, dx)` converted to degrees, applies `deltaAngle` to `m_origState.rotation`, and snaps to `15°` increments if `Shift` is held.
4. **Rotated Resize with Anchor Pinning**:
   If you resize a rectangle that is rotated 45° by dragging its bottom-right handle, naive code causes the top-left corner to drift because `transformOriginPoint` (the center) moves! `SelectTool` solves this cleanly:
   - On press: saves `m_origSceneTransform`, computes the **opposite handle** (`oppositeHandle(handle)`), and records its exact scene position `m_anchorScenePos = m_origSceneTransform.map(item->handlePoint(m_anchorHandle))`.
   - On move: maps `scenePos` back into the item's initial local space (`m_origSceneTransform.inverted().map(scenePos)`), computes clamped `newW, newH` (`>= 4.0` px; preserves aspect ratio if `Shift` is held on corner drags), calls `item->setGeometry(QRectF(0, 0, newW, newH))`, then shifts `item->pos()` by `(m_anchorScenePos - item->mapToScene(item->handlePoint(m_anchorHandle)))`. Result: the opposite corner/edge stays **mathematically pinned** at any rotation angle!
5. **Double-Click & Keyboard**: Double-clicking a `TextItem` enters inline edit mode (`TextEditCommand` on finish). `Delete`/`Backspace` deletes selected items. Arrow keys nudge by `1 px` (or `10 px` with `Shift`).

### 7.2 `ShapeDrawTool`, `PolygonTool`, and `TextTool`
- **`ShapeDrawTool`** (`LineTool`, `RectTool`, `EllipseTool`): On press, uses `ShapeFactory::createShape()` to add a live preview item directly to the scene; on move updates endpoints/rect (with `Shift` for 45° line snap or 1:1 square/circle); on release removes the preview and, if size `>= 2 px`, pushes `AddItemCommand`. Pressing `Esc` cancels cleanly.
- **`PolygonTool`**: Each left-click appends a vertex to `QPolygonF m_points` and updates a temporary `QGraphicsPathItem` dashed preview with a rubber-band segment to the cursor. Clicking within `10 px` of the first vertex (with `>= 3` vertices), double-clicking, or pressing `Enter` commits a `PolygonItem` via `AddItemCommand`. Right-click or `Esc` cancels.
- **`TextTool`**: Clicking an existing `TextItem` edits it in place (`TextEditCommand`). Clicking empty space creates a `TextItem`, starts `beginEditing()`, and on finish either discards it (if blank) or pushes `AddItemCommand`.

### 7.3 `PixelTool`, `BrushTool`, `EraserTool`, `FloodFillTool`
`PixelTool` implements the **Template Method** pattern:

1. `mousePress` ignores clicks outside `artboardRect()`.
2. Calls `ensureRasterized(scene)`:
   - If `scene->hasVectorItems()` is `false`, proceeds immediately.
   - If `true`, calls `scene->confirmRasterization()` (which shows the modal `QMessageBox::question` warning). If the user clicks **No**, painting aborts cleanly without touching anything.
   - If the user clicks **Yes**, `PixelTool` opens a macro `scene->undoStack()->beginMacro(macroTitle())` and pushes `new RasterizeCanvasCommand(scene)`.
3. Delegates to `onPixelPress`, `onPixelMove`, `onPixelRelease`.
4. Closes the macro (`endMacro()`) on `mouseRelease` (or `onDeactivate`).
   Because `RasterizeCanvasCommand` and `RasterEditCommand` are inside the same macro, **one `Ctrl+Z` restores both the pre-edit pixels AND all vector/image items!**

- **`BrushTool`**: Captures `m_beforeImage`, paints anti-aliased `RoundCap` segments directly onto `scene->rasterLayer()->image()` with `QPainter`, expands `m_dirtyRect`, calls `notifyUpdated()`, and on release pushes `RasterEditCommand(scene, m_dirtyRect, beforePatch, afterPatch)`.
- **`EraserTool`**: Subclasses `BrushTool` and simply overrides `strokeColor()` to `Qt::white` and `editCommandText()` to `"Erase"`.
- **`FloodFillTool`**: Uses active `fillColor` (falling back to `strokeColor` when `fillColor` is transparent) and runs an iterative **scanline flood fill** (`FloodFillTool::floodFill`) over `QRgb` scanlines (`qPremultiply(fillColor.rgba())`), returning the exact dirty `QRect` for `RasterEditCommand`.

### 7.4 `CropTool` (`src/tools/CropTool.h/.cpp`)
Dragging creates a selection clamped to `artboardRect()`, drawn with a temporary `CropOverlayItem` (darkened outer region + white dashed border). Confirming via `Enter` (or clicking the **Apply Crop** toolbar button) calls `CropTool::applyCrop(scene)`, which removes the overlay and pushes `CropCanvasCommand`. Pressing `Esc` or switching tools cleans up the overlay cleanly.

---

## Part 8 — UI Layer: Sidebar Tools, Menus, Color Picker, & File I/O (`src/ui/`, `src/io/`)

BholaDraws builds its entire UI in C++ inside `MainWindow` (`src/ui/MainWindow.h/.cpp`) without `.ui` Designer files—giving you full programmatic control over dynamic buttons, icons, and state synchronization.

### 8.1 How Commands & Tools Are Shown in the Sidebar (`setupToolBar`)

Look at `MainWindow::setupToolBar()` in `src/ui/MainWindow.cpp`:

```cpp
void MainWindow::setupToolBar()
{
    auto* toolBar = addToolBar(QStringLiteral("Tools"));
    toolBar->setMovable(false);
    toolBar->setIconSize(QSize(24, 24));
    addToolBar(Qt::LeftToolBarArea, toolBar); // Docks it on the left sidebar

    m_toolActionGroup = new QActionGroup(this);
    m_toolActionGroup->setExclusive(true); // Only one tool checked at a time!
```

Then it iterates over a list of `{ToolType, label, shortcut}` descriptors:

```cpp
    for (const auto& desc : tools) {
        QAction* act = toolBar->addAction(makeToolIcon(desc.type), desc.label);
        act->setCheckable(true);
        act->setShortcut(QKeySequence(desc.shortcut));
        act->setToolTip(desc.label);
        m_toolActionGroup->addAction(act);
        m_toolActions.insert(desc.type, act);
        m_textSensitiveActions.append(act);

        connect(act, &QAction::triggered, this, [this, type = desc.type]() {
            m_scene->setTool(type);
        });
    }
```

Three key Qt lessons here:
1. **`QAction`**: Represents an abstract command/button that can live in a menu, a toolbar, or both, complete with text, icon, tooltip, and keyboard shortcut.
2. **`QActionGroup` with `setExclusive(true)`**: Automatically makes all tool buttons behave like radio buttons—clicking *Brush* unchecks *Select*.
3. **Procedural Icons (`makeToolIcon(ToolType)`)**: Instead of external PNG icon files that could break paths, `makeToolIcon` creates a transparent `24×24` `QPixmap` and draws crisp vector shapes with `QPainter` (arrow for Select, diagonal line, rectangle, ellipse, pentagon, `"T"`, curved stroke, pink tilted eraser, paint bucket, and crop corners), returning `QIcon(pm)`.
4. **Two-way sync**: Clicking a sidebar button calls `m_scene->setTool(type)`, and if code switches tools programmatically (e.g., `onOpenImage()` switches to `ToolType::Select`), `CanvasScene::activeToolChanged` triggers `MainWindow::onActiveToolChanged`, which checks the matching sidebar `QAction`.

### 8.2 Menus, Undo Actions, & Protecting Text Typing (`setupMenus`)

`QUndoStack` has a built-in helper that creates ready-to-use `Undo` and `Redo` `QAction`s whose enabled state and text (`"Undo Move Item"`) update automatically:

```cpp
m_undoAction = m_scene->undoStack()->createUndoAction(this, QStringLiteral("&Undo"));
m_undoAction->setShortcut(QKeySequence::Undo);
m_redoAction = m_scene->undoStack()->createRedoAction(this, QStringLiteral("&Redo"));
m_redoAction->setShortcuts({QKeySequence(QStringLiteral("Ctrl+Y")),
                            QKeySequence(QStringLiteral("Ctrl+Shift+Z"))});
```

**Why `m_textSensitiveActions` exists:**
Because tool buttons have single-letter shortcuts (`V`, `L`, `R`, `B`, `T`...) and Edit has `Delete` / `Ctrl+C`, what happens if the user is typing `"Hello World"` inside a `TextItem` and presses `b` or `Backspace`/`Delete`? Without protection, Qt's `QAction` shortcuts would intercept the key and switch to the Brush tool or delete the whole text box!

To solve this, `MainWindow` puts all tool actions + Cut/Copy/Paste/Duplicate/Delete into `m_textSensitiveActions` and connects `CanvasScene::textEditingChanged(bool editing)` to:

```cpp
void MainWindow::onTextEditingChanged(bool editing)
{
    for (QAction* act : m_textSensitiveActions) {
        if (act) {
            act->setEnabled(!editing);
        }
    }
    if (!editing) {
        onSelectionChanged();
    }
}
```
While typing text, those shortcuts are disabled; as soon as text editing ends, they are re-enabled.

### 8.3 What Code Makes the Color Picker & Style Bar (`setupStyleBar`)

The top toolbar (`Qt::TopToolBarArea`) holds the **Stroke Color Picker**, **Fill Color Picker**, **No Fill toggle**, **Quick Color Swatches**, **Thickness**, **Font Size**, and **Contextual Crop buttons**.

Let's look at the exact pieces that make the color picker work:

#### 1. Drawing the Color Swatch Icon (`makeColorSwatchIcon`)
```cpp
QIcon MainWindow::makeColorSwatchIcon(const QColor& color) const
{
    QPixmap pm(18, 18);
    pm.fill(Qt::transparent);
    QPainter p(&pm);
    if (color.alpha() == 0) {
        // White box with a red diagonal slash for transparent/No Fill
        p.fillRect(1, 1, 16, 16, Qt::white);
        p.setPen(QPen(Qt::red, 2.0));
        p.drawLine(2, 16, 16, 2);
    } else {
        p.fillRect(1, 1, 16, 16, color);
    }
    p.setPen(QColor(80, 80, 80));
    p.drawRect(1, 1, 15, 15);
    return QIcon(pm);
}
```

#### 2. The Stroke & Fill Color Picker Buttons + `QColorDialog`
In `setupStyleBar()`:
```cpp
m_strokeColorBtn = new QToolButton(this);
m_strokeColorBtn->setToolButtonStyle(Qt::ToolButtonTextBesideIcon);
m_strokeColorBtn->setText(QStringLiteral("Stroke"));
connect(m_strokeColorBtn, &QToolButton::clicked, this, &MainWindow::onPickStrokeColor);
styleBar->addWidget(m_strokeColorBtn);
```

When clicked, `onPickStrokeColor()` opens Qt's built-in **`QColorDialog::getColor(...)`**:
```cpp
void MainWindow::onPickStrokeColor()
{
    const ItemStyle cur = m_scene->currentStyle();
    const QColor chosen = QColorDialog::getColor(cur.strokeColor, this, QStringLiteral("Stroke / Text Color"));
    if (!chosen.isValid()) {
        return; // User clicked Cancel
    }

    ItemStyle next = cur;
    next.strokeColor = chosen;
    m_scene->applyStyleToSelection(next);
    updateStyleControls(next);
}
```
And `onPickFillColor()` works the same way (using `m_lastSolidFillColor` as the initial dialog color if the current fill is transparent). Clicking the checkable `m_noFillBtn` toggles `fillColor` between `Qt::transparent` and `m_lastSolidFillColor`.

#### 3. Quick Color Palette Swatches
Right next to the buttons, `setupStyleBar()` loops over a list of preset `QColor`s and builds clickable `QToolButton` swatches:
```cpp
const QList<QColor> palette = {
    Qt::black, Qt::white, QColor(220, 38, 38), QColor(22, 163, 74),
    QColor(37, 99, 235), QColor(234, 179, 8), QColor(234, 88, 12), QColor(147, 51, 234)
};
for (const QColor& c : palette) {
    auto* swatch = new QToolButton(this);
    swatch->setIcon(makeColorSwatchIcon(c));
    swatch->setToolTip(QStringLiteral("Set Stroke Color (%1)").arg(c.name()));
    connect(swatch, &QToolButton::clicked, this, [this, c]() {
        ItemStyle style = m_scene->currentStyle();
        style.strokeColor = c;
        m_scene->applyStyleToSelection(style);
        updateStyleControls(style);
    });
    styleBar->addWidget(swatch);
}
```

#### 4. Preventing Signal Feedback Loops (`m_updatingStyleUI`)
When you select an existing red rectangle on the canvas, `onSelectionChanged()` calls `updateStyleControls(item->style())`, which calls `m_strokeWidthSpin->setValue(...)` and `m_noFillBtn->setChecked(...)`.
Normally, `QSpinBox::setValue` emits `valueChanged`, which would trigger `onStrokeWidthChanged()`, pushing a redundant `StyleChangeCommand`!
Wrapping `updateStyleControls()` in `m_updatingStyleUI = true; ... m_updatingStyleUI = false;` (and checking `if (m_updatingStyleUI) return;` at the top of slots) cleanly stops that feedback loop.

### 8.4 `NewCanvasDialog` & `ImageExporter`
- **`NewCanvasDialog`** (`src/ui/NewCanvasDialog.h/.cpp`): Uses `QFormLayout`, a `QComboBox` of presets (`1280×720`, `1920×1080`, `1000×1000`, `800×600`, `Custom`), two `QSpinBox`es (`64..8192 px`), and `QDialogButtonBox(Ok | Cancel)`.
- **`ImageExporter`** (`src/io/ImageExporter.h/.cpp`):
  - `loadImage()` uses `QImageReader` with `setAutoTransform(true)` (respects JPEG EXIF orientation) and returns `QPixmap::fromImage(img)`.
  - `exportArtboard()` calls `scene->finishTextEditing()`, renders `scene->renderFlattenedArtboard(true)`, converts to `Format_RGB32` if saving `.jpg`/`.jpeg` (quality `95`), and calls `rendered.save(filePath, format, quality)`.

---

## Part 9 — Practical Extension Recipes (Add a Color & Add a New Tool)

Because BholaDraws follows **Open/Closed** and **Strategy/Factory** principles, extending it is clean and localized.

### Recipe A: How to Add a New Color to the Quick Palette

Suppose you want to add **Cyan (`QColor(6, 182, 212)`)** and **Pink (`QColor(236, 72, 153)`)** to the quick color bar.

Open `src/ui/MainWindow.cpp` and go to `MainWindow::setupStyleBar()`:

```cpp
    // Quick color swatches
    const QList<QColor> palette = {
        Qt::black, Qt::white, QColor(220, 38, 38), QColor(22, 163, 74),
        QColor(37, 99, 235), QColor(234, 179, 8), QColor(234, 88, 12), QColor(147, 51, 234),
        QColor(6, 182, 212),   // <-- New Cyan swatch
        QColor(236, 72, 153)   // <-- New Pink swatch
    };
```

Rebuild and run—the new swatches appear automatically with icons, tooltips, and live-selection + undo support!

*(Bonus: Want `Shift+Click` on a swatch to set the **Fill** color instead of Stroke? Inside the swatch lambda, check `if (QApplication::keyboardModifiers() & Qt::ShiftModifier) { style.fillColor = c; } else { style.strokeColor = c; }`!)*

---

### Recipe B: How to Add a New Vector Shape & Tool (Example: `StarItem` + `StarTool`)

Follow these 6 steps—notice **`CanvasScene` needs ZERO edits**:

1. **Create `src/items/StarItem.h` and `src/items/StarItem.cpp`** subclassing `CanvasItem`:
   - Implement `clone()`, `setGeometry(const QRectF& rect)`, `localGeometry()`, `shape()`, and `paintContent(QPainter*)`.
   - Inside `paintContent()`, compute the 10 alternating outer/inner star points scaled inside `m_rect`, then call `painter->drawPolygon(starPoly)`.
2. **Register in `ShapeFactory`** (`src/items/ShapeFactory.h/.cpp`):
   - Add `Star` to `enum class ShapeType`.
   - Add `case ShapeType::Star: return std::make_unique<StarItem>(style);` in `ShapeFactory::createShape()`.
3. **Add `ToolType::Star`** in `src/tools/Tool.h`:
   - Add `Star` to `enum class ToolType`.
4. **Create `StarTool`** in `src/tools/ShapeDrawTool.h`:
   ```cpp
   class StarTool : public ShapeDrawTool {
   public:
       StarTool() : ShapeDrawTool(ShapeType::Star, ToolType::Star) {}
   };
   ```
   *(All click-drag creation, `Shift` 1:1 constraint, `Esc` cancel, and `AddItemCommand` undo/redo work automatically via `ShapeDrawTool`!)*
5. **Register in `ToolFactory`** (`src/tools/ToolFactory.cpp`):
   - Add `case ToolType::Star: return std::make_unique<StarTool>();`.
6. **Add to Sidebar & CMakeLists.txt**:
   - In `MainWindow::setupToolBar()` (`src/ui/MainWindow.cpp`), add `{ToolType::Star, QStringLiteral("Star (S)"), QStringLiteral("S")}` to `tools`.
   - In `MainWindow::makeToolIcon()`, add `case ToolType::Star:` to draw a small 5-point star icon.
   - Add `src/items/StarItem.h` and `src/items/StarItem.cpp` to `CORE_SOURCES` in `CMakeLists.txt`.

---

### Recipe C: How to Add a New Pixel Tool (Example: `HighlighterTool`)

Want a semi-transparent marker/highlighter brush? Subclass `BrushTool` (`src/tools/BrushTool.h`):

1. Add `Highlighter` to `enum class ToolType` in `src/tools/Tool.h`.
2. Create `HighlighterTool : public BrushTool` and override:
   - `toolType()` → `ToolType::Highlighter`
   - `macroTitle()` → `"Rasterize & Highlight"`
   - `editCommandText()` → `"Highlight"`
   - `strokeColor(const CanvasScene* scene)` → return `QColor(c.red(), c.green(), c.blue(), 90)` (translucent version of active stroke color!).
3. Register it in `ToolFactory` and add a button in `MainWindow::setupToolBar()` + `makeToolIcon()`, plus add its `.h/.cpp` to `CMakeLists.txt`.

All rasterization warning prompts, atomic undo macros, and dirty-rect `RasterEditCommand` patches work automatically from `PixelTool` and `BrushTool`!

---

## Part 10 — Building, Running, and Testing in Qt Creator & Terminal

### In Qt Creator
1. **File → Open File or Project...** → select `/home/hassaan/BholaDraws/CMakeLists.txt`.
2. Pick your **Qt 6 Desktop** kit and click **Configure Project**.
3. Bottom-left build selector:
   - Choose **`BholaDraws`** and press **Run (`Ctrl+R`)** to launch the GUI app.
   - Open **Tests** pane (or select **`BholaDrawsTests`** target) to run all unit & integration tests.

### From the Terminal (Linux)
```bash
# 1. Configure CMake (Ninja generator)
cmake -S /home/hassaan/BholaDraws -B /home/hassaan/BholaDraws/build/Desktop_Debug -G Ninja

# 2. Build app + tests
CCACHE_DISABLE=1 cmake --build /home/hassaan/BholaDraws/build/Desktop_Debug

# 3. Run the automated QtTest suite (headless offscreen)
ctest --test-dir /home/hassaan/BholaDraws/build/Desktop_Debug --output-on-failure -V

# 4. Launch the desktop app
/home/hassaan/BholaDraws/build/Desktop_Debug/BholaDraws
```

---

Happy coding with Qt 6 and C++17!
