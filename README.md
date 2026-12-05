# awesome-lilygo-t-watch

EspHub projects and firmware examples for LILYGO T-Watch series.

## On EspHub

[EspHub](https://esphub.ai) gives coding agents such as Claude Code, Codex, and Cursor MCP tools to build, wirelessly OTA-flash, roll back, and remotely access ESP32 boards. The projects in this repository are published to the EspHub catalog and can be installed over the air.

- **Board pages:** [LILYGO T-Watch S3](https://esphub.ai/boards/lilygo/t-watch-s3) · [LILYGO T-Watch Ultra](https://esphub.ai/boards/lilygo/t-watch-ultra)
- **Project pages:** [LILYGO LVGL Music Demo](https://esphub.ai/projects/lilygo-lvgl-music-demo)
- **Compare:** [ESP32-S3 boards with display](https://esphub.ai/boards/best/esp32-s3-display) · [ESP32 boards for voice & AI assistants](https://esphub.ai/boards/best/esp32-voice-ai) · [Battery-powered ESP32 boards](https://esphub.ai/boards/best/esp32-battery)
- **Browse:** [All LILYGO boards](https://esphub.ai/boards/lilygo) · [All ESP32 boards](https://esphub.ai/boards) · [All projects](https://esphub.ai/projects)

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
