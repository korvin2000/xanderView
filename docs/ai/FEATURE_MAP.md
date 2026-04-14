# Feature Map (Human View)

Canonical source: `docs/ai/FEATURE_MAP.yaml`.

## How to use
1. Find feature id in YAML.
2. Jump to listed `entry_points` and `main_classes`.
3. Validate behavior from `evidence` files before changing code.

## Active modules
- `xanderView`: app/UI/runtime workflows.
- `commons-j7`: shared utilities + native loader.
- `thirddep-j7`: vendored codec/archive/native wrappers.


## Quick feature index
| Feature id | Status | Main classes |
|---|---|---|
| `startup_bootstrap` | confirmed | `MainEntryPoint`, `MainWindow`, `CopyService`, `OrientationStore` |
| `ui_shell_and_input` | confirmed | `MainWindow`, `ImageCanvas`, `MultiShell` |
| `scan_and_archive_traversal` | confirmed | `CommonContainer`, `FileReader`, `SevenZipReader` |
| `image_decode_render_pipeline` | confirmed | `ImageLoader`, `ImageAbstract`, `TJDecompressor` |
| `encrypted_custom_image_handling` | confirmed | `Encryptor`, `ImageDec`, `ImageEnc`, `ImageAimDec` |
| `resize_rotate_gamma` | confirmed | `ImageCanvas`, `ScaleFactory`, `GammaCorrection` |
| `sort_filter_selection` | confirmed | `ComparatorFactory`, `CommonContainerExt`, `Selector` |
| `copy_collect_export` | confirmed | `CopyService`, `CopyLogger`, `ImageEnc`, `ImageDec` |
| `config_logging_state` | confirmed | `ApplConfiguration`, `OrientationStore`, `Shutdown` |
| `native_integration_and_codecs` | confirmed | `LibraryLoader`, `SevenZip`, `TJDecompressor` |

## Uncertain areas (inferred)
- Filter subsystem runtime integration path.
- Concrete `.xav` decode path.
