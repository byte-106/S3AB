# s3ab 🛡️ (S3 AdBlock)

**s3ab** is a tiny, beginner-friendly **DNS ad blocker** for the **ESP32-S3** (made for ESP32-S3 N16R8 UNO, 16MB flash / 8MB PSRAM). Think of it like a mini Pi-hole: devices on your Wi-Fi ask it for website addresses, and it answers `0.0.0.0` for known ad/tracker/bad domains.

> Based on the awesome [M-Abozaid/esp32-c3-adblock](https://github.com/M-Abozaid/esp32-c3-adblock) project, adapted/reused for ESP32-S3 as `s3ab`.

## What it can do

- 🚫 Block ads/trackers (and other domains you add) by DNS sinkholing
- 🌐 Simple web dashboard at `http://s3ab.local`
- 📶 Easy Wi-Fi setup: if not configured, it opens an AP like `s3ab-XXXX`
- 🧾 Upload custom blocklists (`.bin`) from the dashboard
- ⏸️ Pause/resume blocking, ban clients, add custom domains
- 🔄 OTA updates (firmware/blocklist over Wi-Fi once set up)

## Quick start (PlatformIO)

1. **Clone and open the project**
   ```bash
   git clone <your-repo-url>
   cd s3ab
   ```

2. **Create your secrets file** (this file is gitignored)
   ```bash
   cp src/secrets.example.h src/secrets.h
   ```
   Edit `src/secrets.h` and set real values for:
   - `WEB_USER` / `WEB_PASS` (dashboard login)
   - `OTA_PASS` (OTA password)
   - `WIFI_SSID` / `WIFI_PASS` are optional (you can use the captive portal instead)

3. **Build the default blocklist**
   ```bash
   python3 tools/build_blocklist.py data/blocklist.bin
   ```

4. **Flash firmware + filesystem**
   ```bash
   pio run -e s3ab -t upload
   pio run -e s3ab -t uploadfs
   ```

5. **Find it on your network**
   - Open serial monitor: `pio device monitor`
   - Dashboard: `http://s3ab.local` (or the device IP)

## How to use it

- Set your device/router DNS to your **s3ab IP**.
- Test it:
  ```bash
  dig @<s3ab-ip> doubleclick.net   # should return 0.0.0.0
  dig @<s3ab-ip> example.com       # should return a real IP
  ```

> DNS blocking only works for devices using s3ab as DNS. It can’t catch everything (VPNs, Private DNS/DoH, mobile data, or content inside allowed domains), but it’s a fun and useful little network blocker.

## Custom blocklists

Build a `.bin` from hosts/domain/AdGuard `||domain^` sources:

```bash
python3 tools/build_blocklist.py ~/Downloads/mylist.bin [urls-or-files...]
```

Then upload it in the dashboard: **Blocklist → Upload**.

## Project layout

- `src/main.cpp` - firmware logic (DNS sinkhole, web UI/API, Wi-Fi, OTA)
- `src/page.h` - dashboard page
- `tools/build_blocklist.py` - converts domain lists to 5-byte hash `.bin`
- `partitions_16mb.csv` - 16MB dual-OTA + large LittleFS layout

## Credits & license

- Core idea/original code: [M-Abozaid/esp32-c3-adblock](https://github.com/M-Abozaid/esp32-c3-adblock)
- Inspired by [s60sc/ESP32_AdBlocker](https://github.com/s60sc/ESP32_AdBlocker)

MIT License - see [LICENSE](LICENSE).
