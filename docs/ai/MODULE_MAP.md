# Module Map

## Reactor modules (root `pom.xml`)
- `commons-j7`
- `thirddep-j7`
- `xanderView`

## Responsibilities

### xanderView (application)
Owns runtime behavior and product workflows:
- startup and window lifecycle (`MainEntryPoint`, `MainWindow`)
- path traversal and image set model (`CommonContainer`, readers)
- decode/render pipeline (`ImageLoader`, `ImageCanvas`)
- image transforms (`scale`, `orientation`, `process`)
- copy/export workflows (`CopyService`)
- config/state persistence (`ApplConfiguration`, `OrientationStore`)

### commons-j7 (shared infra)
Owns reusable support code used by app/vendor layers:
- native extraction/loading (`net.j7.commons.jni.LibraryLoader`)
- shared IO/file/collections/utils helpers

### thirddep-j7 (vendored dependency layer)
Owns bundled third-party implementations/wrappers:
- 7-zip binding (`net.sf.sevenzipjbinding`)
- TurboJPEG bindings (`org.libjpegturbo.turbojpeg`)
- AVIF/WebP/JPEG-XL ImageIO providers + SPI resources
- SWT source bundle used by this project

## Boundary rules for contributors/agents
- Prefer edits in `xanderView` first for behavior changes.
- Put generic reusable helper logic in `commons-j7`.
- Treat `thirddep-j7` as vendored: edit only when wrapper/dependency behavior is the direct task.
