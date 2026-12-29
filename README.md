<div align="center">

# PulseOTA

**Hardened, production-grade ESP32 OTA firmware updates — powered by GitHub Releases.**

Stream firmware OTA updates directly from GitHub Releases with SHA-256 integrity verification, strict ECDSA P-256 signature validation, automatic retries, private-repo auth, FreeRTOS-safe state, and a one-line `otaLoop()` scheduler.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![PlatformIO](https://img.shields.io/badge/PlatformIO-Compatible-orange.svg?logo=platformio)](https://github.com/m-zeeshanbaitussalam/PulseOTA)
[![Arduino](https://img.shields.io/badge/Arduino-Library-blue.svg?logo=arduino)](https://www.arduino.cc/reference/en/libraries/)
[![GitHub Release](https://img.shields.io/github/v/release/m-zeeshanbaitussalam/PulseOTA?logo=github)](https://github.com/m-zeeshanbaitussalam/PulseOTA/releases/latest)
[![ESP32](https://img.shields.io/badge/ESP32-S3%20%7C%20S2%20%7C%20Classic-red.svg)](https://www.espressif.com/en/products/socs/esp32)

Maintained by **[m-zeeshanbaitussalam](https://github.com/m-zeeshanbaitussalam)** · Built as a hardened, feature-packed evolution of GitReleaseOTA.

</div>

---

## What's New in PulseOTA v2.1.0

- **`otaCheckBlocking()`** — synchronous version check with automatic retry support.
- **`otaLoop(intervalMs, autoInstall)`** — one-line periodic check & optional auto-install helper for `loop()`.
- **`otaSetRetryPolicy(maxRetries, retryDelayMs)`** — automatic retries on transient HTTP errors.
- **`otaSetAuthToken(token)`** — optional Bearer token header for private GitHub repos or authenticated proxies.
- **`otaSetUserAgent(userAgent)`** — customizable HTTP User-Agent (default: `ESP32-PulseOTA/<version>`).
- **`otaSetRebootEnabled(bool)`** — optionally disable automatic `ESP.restart()` after flash so you can flush logs or notify MQTT first.
- **`otaSetSuccessCallback(cb)`** — hook invoked right after flash + SHA-256 verification succeed.
- **`otaGetProgressPercent()`** — thread-safe `0–100` download progress percentage.

## Bug Fixes (from v2.0.0)

- Fixed buffered-tail download truncation on `Connection: close`.
- Added null `http.getStreamPtr()` guard.
- Fixed `GroSha256::begin()` context reuse leak.
- Enforced `mbedtls_pk_can_do(&pk, MBEDTLS_PK_ECDSA)` alongside 256-bit key check.
- Strict SemVer build metadata validation (rejects empty `+` and invalid chars).
- JSON negative brace/bracket depth guard.
- Resets `s_info` on `otaBegin()` reconfigure.
- Rejects `.` and `..` in `validRepoName()`.
- Lazy FreeRTOS mutex initialization.

---

## Quick Start

```cpp
#include <WiFi.h>
#include <PulseOTA.h>

const char* FW_VERSION_STR = "2.1.0";

void setup() {
  Serial.begin(115200);
  WiFi.begin("SSID", "PASSWORD");
  while (WiFi.status() != WL_CONNECTED) delay(500);

  otaBegin("m-zeeshanbaitussalam", "your-releases-repo", FW_VERSION_STR);
  otaSetRetryPolicy(3, 2000);
  otaSetSuccessCallback([]() { Serial.println("[OTA] Ready to reboot!"); });
}

void loop() {
  // Check every 6 hours and install automatically if a newer version is found
  otaLoop(6UL * 60 * 60 * 1000, true);
  delay(100);
}
```

### PlatformIO

```ini
lib_deps = https://github.com/m-zeeshanbaitussalam/PulseOTA.git
```

---

## License

MIT — see [LICENSE](LICENSE).
Original GitReleaseOTA copyright retained; PulseOTA v2.x bug fixes, features, and rebrand by [m-zeeshanbaitussalam](https://github.com/m-zeeshanbaitussalam).
