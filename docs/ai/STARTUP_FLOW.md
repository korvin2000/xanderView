# Startup Flow

Canonical entrypoint: `org.delafer.xanderView.gui.MainEntryPoint`.

## Bootstrap sequence
1. `MainEntryPoint.main(args)`
   - Sets Java2D/HiDPI properties.
   - Registers shutdown hook via `Shutdown.addHook()`.
   - Disables metrics with `Metrics.enable(false)`.
   - Calls `initializeApp()`.
   - Opens UI with `new MainWindow().open(toOpen)`.

2. `MainEntryPoint.initializeApp()`
   - `ImageRepository.loadImages()` (UI/icon assets).
   - `OrientationStore.instance().load()` (persisted per-image view state).
   - `CopyService.instance()` (copy target index + watcher).

3. `MainWindow.open(path)`
   - Builds container: `new CommonContainerExt(path)`.
   - Initializes display and key filter.
   - Creates SWT shell and embeds AWT canvas via `SWT_AWT.new_Frame(...)`.
   - Loads initial image if available.
   - Runs SWT event loop.

4. Data source selection (`CommonContainer.getReader`)
   - Archive file extension (`ArcTypes`) -> `SevenZipReader`.
   - Otherwise -> `FileReader` (recursive mode depends on config).

5. First image render
   - `ImageLoader.loadImage(...)` picks decoder by `ImageType`.
   - JPEG fast path via `TJDecompressor`; fallback via `ImageIO.read`.
   - `ImageCanvas.setImage(...); showImage()` handles resize/orientation/gamma.

## Control-plane files
- `xanderView/pom.xml`: shaded jar `mainClass` = `org.delafer.xanderView.gui.MainEntryPoint`.
- `xanderView/src/main/resources/xander.properties`: baseline config resource.

## Invariants for future changes
- `initializeApp()` must run before UI open, otherwise orientation/copy state can be stale.
- Reader selection must remain deterministic (`archive` vs `filesystem`) to avoid wrong traversal mode.
- UI uses SWT+AWT bridge; thread handoff (AWT `EventQueue` + SWT `Display`) is critical.
