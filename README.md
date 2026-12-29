<div align="center">

# GitFlashOTA

**Hardened, production-grade ESP32 OTA firmware updates — powered by GitHub Releases.**

Stream firmware OTA updates directly from GitHub Releases with SHA-256 integrity verification, strict ECDSA P-256 signature validation, FreeRTOS-safe state, and a one-command release pipeline.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![PlatformIO](https://img.shields.io/badge/PlatformIO-Compatible-orange.svg?logo=platformio)](https://github.com/m-zeeshanbaitussalam/GitFlashOTA)
[![Arduino](https://img.shields.io/badge/Arduino-Library-blue.svg?logo=arduino)](https://www.arduino.cc/reference/en/libraries/)
[![GitHub Release](https://img.shields.io/github/v/release/m-zeeshanbaitussalam/GitFlashOTA?logo=github)](https://github.com/m-zeeshanbaitussalam/GitFlashOTA/releases/latest)
[![ESP32](https://img.shields.io/badge/ESP32-S3%20%7C%20S2%20%7C%20Classic-red.svg)](https://www.espressif.com/en/products/socs/esp32)

Maintained by **[m-zeeshanbaitussalam](https://github.com/m-zeeshanbaitussalam)** · Built as an improved, bug-fixed fork & rebrand of GitReleaseOTA.

</div>

---

## What's Fixed & Improved in GitFlashOTA v2.0.0

- **Fixed buffered-tail download truncation** — `otaInstall()` now drains remaining `stream->available()` bytes even after the server sends `Connection: close`.
- **Fixed null HTTP stream dereference** — safely fails with `OTA_ERROR_HTTP` if `http.getStreamPtr()` returns `nullptr`.
- **Fixed `GroSha256::begin()` context reuse leak** — properly frees and re-initializes the mbedTLS MD context when `begin()` is called again.
- **Hardened ECDSA signature verification** — explicitly enforces `mbedtls_pk_can_do(&pk, MBEDTLS_PK_ECDSA)` alongside the 256-bit key length check.
- **Strict SemVer build metadata validation** — rejects empty `+` or invalid characters in build metadata (`1.0.0+`).
- **JSON negative depth guard** — stops immediately on malformed JSON with stray closing `}` / `]` tokens.
- **Stale state reset on reconfigure** — calling `otaBegin()` again cleanly resets `s_info`.
- **Rejected `.` and `..` in `validRepoName()`** — prevents path traversal segments in GitHub URLs.
- **Lazy FreeRTOS mutex initialization** — avoids static constructor ordering issues across ESP-IDF/Arduino cores.

---

## Quick Start

### PlatformIO

```ini
lib_deps = https://github.com/m-zeeshanbaitussalam/GitFlashOTA.git
```

### Arduino IDE

Download the ZIP from [Releases](https://github.com/m-zeeshanbaitussalam/GitFlashOTA/releases) and go to **Sketch → Include Library → Add .ZIP Library**.

### Minimal Example

```cpp
#include <WiFi.h>
#include <GitFlashOTA.h>

const char* FW_VERSION_STR = "2.0.0";

void setup() {
  Serial.begin(115200);
  WiFi.begin("SSID", "PASSWORD");
  while (WiFi.status() != WL_CONNECTED) delay(500);

  otaBegin("m-zeeshanbaitussalam", "your-releases-repo", FW_VERSION_STR);
  otaCheckAsync();
}

void loop() {
  if (otaGetState() == OTA_UPDATE_AVAILABLE) {
    String err = otaInstall();
    if (!err.isEmpty()) Serial.println("[OTA] failed: " + err);
  }
  delay(100);
}
```

---

## Features

- **GitHub Releases as OTA CDN** — no custom server required
- **Streaming SHA-256 verification** — hardware-accelerated via mbedTLS; releases without `sha256` are refused by default
- **Strict ECDSA P-256 signing** — verifies `<version>:<sha256>` with `otaSetPublicKey()`
- **Semantic version comparison** — `1.10.0 > 1.9.0`, pre-releases, `v` prefix, strict build metadata
- **Non-blocking FreeRTOS checks** — core 0 task with thread-safe `otaGetInfo()` / `otaGetState()`
- **Maintenance, failure & progress callbacks** — cleanly pause/resume hardware around flashing
- **Rollback hooks** — `otaIsPendingVerify()` and `otaMarkValid()` for ESP-IDF rollback-enabled bootloaders
- **Automated release pipeline** — `./release.sh patch|minor|major "notes"` (supports `--dry-run`, `--no-commit`, `keygen`)

---

## License

MIT — see [LICENSE](LICENSE).
Original GitReleaseOTA copyright retained; v2.0.0 bug fixes, hardening, and rebrand by [m-zeeshanbaitussalam](https://github.com/m-zeeshanbaitussalam).
