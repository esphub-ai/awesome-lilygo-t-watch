# awesome-lilygo-t-watch

EspHub projects and firmware examples for LILYGO T-Watch series.

## Supported Boards

| Board ID | Model | SoC | Flash | PSRAM |
|---|---|---|---|---|
| `lilygo/t-watch-s3` | LILYGO T-Watch S3 | `esp32s3` | 16 MB (Quad) | Octal |
| `lilygo/t-watch-ultra` | LILYGO T-Watch Ultra | `esp32s3` | 16 MB (Quad) | Octal |

## Projects

| Slug | Name | Boards | EspHub Project ID |
|---|---|---|---|
| `t-watch-s3-hello-display` | T-Watch S3 Hello Display | `lilygo/t-watch-s3` | `a6a014e4-701c-4145-9ab8-5d593f6ec701` |
| `t-watch-ultra-hello-display` | T-Watch Ultra Hello Display | `lilygo/t-watch-ultra` | `536ea41c-639e-47c9-bcd1-2bb2edb6a79d` |

## Local Validation & Build

```bash
npm run validate
npm test
python3 scripts/build.py --all --out dist
```

## Return to EspHub Bootloader

For an in-app **Return to EspHub Bootloader** action, include `eh_agent.h` and call `eh_enter_bootloader()` after `eh_agent_start()` succeeds. The device restarts on success. If the call returns an error, report it in the application.
