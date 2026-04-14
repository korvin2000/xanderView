# FAQ for Future Agents

## Where do I start for any feature lookup?
Start with `docs/ai/FEATURE_MAP.yaml` (canonical), then jump to listed entry points and evidence files.

## What is the startup entrypoint?
`org.delafer.xanderView.gui.MainEntryPoint` (`main`), then `initializeApp()`, then `MainWindow.open(...)`.

## Where is filesystem/archive traversal implemented?
- `CommonContainer.getReader(...)`
- `FileReader` (filesystem + watch service)
- `SevenZipReader` (archive enumeration)

## Where are decode paths implemented?
- `ImageLoader.loadImage(...)` dispatch by `ImageType`
- `ImageLoader.loadJpegImage(...)` for TurboJPEG fast path
- `ImageIO` SPI providers under `thirddep-j7/src/main/resources/META-INF/services/...`

## Where are encrypted/custom formats handled?
- `.cry`: `ImageDec`, `ImageEnc`, `Encryptor`, `ApplConfiguration` (`cry.keyfile`)
- `.aim`: `ImageAimDec.extractFirstFile(...)`

## Where are copy/export workflows?
- Key mappings: `MainWindow.bindKeyEvent(...)`
- Execution: `CopyService.copy(...)` / `copySync(...)`
- Logging: `CopyLogger` when config `history` is enabled

## Where are resize/rotate/gamma features?
- `ImageCanvas` render path
- `ScaleFactory` and concrete resizers
- `orientation` package + `GammaCorrection`

## Where is persisted state/config?
- `ApplConfiguration` (`xander.properties` in appdata)
- `OrientationStore` (per-image orientation/zoom/offset/gamma bit-packed state)
- `Shutdown.addHook()` triggers save path
