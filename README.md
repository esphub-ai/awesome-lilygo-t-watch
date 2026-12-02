# awesome-lilygo-t-watch

EspHub projects and firmware examples for LILYGO T-Watch series.

## Supported Boards

| Board ID | Model | SoC | Flash | PSRAM |
|---|---|---|---|---|
| `lilygo/t-watch-s3` | LILYGO T-Watch S3 | `esp32s3` | 16 MB (Quad) | Octal |
| `lilygo/t-watch-ultra` | LILYGO T-Watch Ultra | `esp32s3` | 16 MB (Quad) | Octal |

## Projects (1)

| Slug | Name | Boards | EspHub Project ID |
|---|---|---|---|
| [lvgl-music-demo](projects/lvgl-music-demo) | T-Watch S3 LVGL Music Demo | `lilygo/t-watch-s3` | `eb8458a4-2743-40bd-a471-88ccc37ee3db` |

## Local Validation & Build

```bash
npm run validate
npm test
python3 scripts/build.py --all --out dist
```

## Return to EspHub Bootloader

For an in-app **Return to EspHub Bootloader** action, include `eh_agent.h` and call `eh_enter_bootloader()` after `eh_agent_start()` succeeds. The device restarts on success. If the call returns an error, report it in the application.
