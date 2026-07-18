# BA.SEW Firmware — ESP32-S3 SOS GPS Tracker

**Thiết bị cảnh báo khẩn cấp thông minh**: GPS realtime · SOS SMS/gọi cascade · geofence · 4G LTE (SIM7680C) + WiFi fallback · FreeRTOS đa nhiệm.

<p align="center">
  <img alt="ESP32" src="https://img.shields.io/badge/ESP32--S3-E7352C?style=for-the-badge&logo=espressif&logoColor=white" />
  <img alt="FreeRTOS" src="https://img.shields.io/badge/FreeRTOS-multicore-000000?style=for-the-badge" />
  <img alt="PlatformIO" src="https://img.shields.io/badge/PlatformIO-orange?style=for-the-badge&logo=platformio&logoColor=white" />
  <img alt="4G LTE" src="https://img.shields.io/badge/SIM7680C-4G_LTE-blue?style=for-the-badge" />
  <img alt="Cloudflare" src="https://img.shields.io/badge/Cloudflare_Workers-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" />
</p>

> Full-stack IoT: **firmware nhúng + edge backend + web map + landing bán hàng**.

---

## Demo / ecosystem

| Thành phần | Repo / path | Live |
|---|---|---|
| Firmware (repo này) | `src/` · PlatformIO | — |
| Edge API | `cloudflare/` Worker + KV | deploy bằng Wrangler |
| Self-host relay | `selfhost-relay/` | Node `POST /update` |
| Web map source | `webtool/` | React + Leaflet |
| Map production | [`Tracking_page`](https://github.com/ThanhVu220809/Tracking_page) | [Live map](https://thanhvu220809.github.io/Tracking_page/) |
| Landing bán hàng | [`Landing_page`](https://github.com/ThanhVu220809/Landing_page) | GitHub Pages |

---

## Hardware & board

- **MCU**: ESP32-S3 (LilyGO T-Display-S3 / NodeMCU-32S3 dev) · PSRAM · LittleFS 16MB
- **Modem**: SIM7680C — SMS, voice call, HTTP qua AT command
- **GNSS**: GPS module + **AssistNow (A-GPS)** cold-start nhanh hơn
- **HMI**: nút SOS cứng · buzzer · NeoPixel / status LED · (SSD1306 optional)
- **Config**: Captive portal WiFi — cấu hình không cần reflash

---

## Vì sao architecture này “pro”?

### 1. FreeRTOS — không nhồi hết vào `loop()`

| Task | Việc |
|---|---|
| `gpsTask` | Đọc NMEA · parse TinyGPSPlus · lat/lng/speed/HDOP/sats |
| `simInit` | Power-on modem · đăng ký mạng · PDP · HTTP |
| `sigMon` | Giám sát CSQ (SIM) + RSSI (WiFi) |
| `btnTask` | Debounce · double-click / hold / long-hold |
| `ledTask` | Hiệu ứng LED theo trạng thái mạng/GPS/SOS |
| `monTask` | Debug log định kỳ |
| `loop` / tracking | Adaptive HTTP POST toạ độ |

Mutex serial log, pin task theo core — ổn định khi SOS và tracking tranh modem.

### 2. SOS workflow (tính mạng)

```text
Double-click  → SMS + call cascade, buzzer TẮT (im lặng)
Hold 1–3s     → SMS + call + buzzer hú SOS
Hold > 3s     → Hủy SOS / tắt còi

SOS active    → tạm dừng tracking HTTP (nhường modem cho khẩn cấp)
SMS fanout    → CALL_1, CALL_2, CALL_3, HOTLINE (nội dung + Google Maps link)
Call cascade  → gọi tuần tự đến khi có người nghe
```

### 3. Tracking thích ứng (tiết kiệm data & quota)

| Trạng thái | Nhịp POST |
|---|---|
| Đang di chuyển | ~10 phút / lần |
| Đứng yên | ~30 phút / lần |
| Di chuyển đủ xa | tăng nhịp |
| SOS active | pause tracking |

Payload JSON: `deviceId`, lat/lng, geofence on/off, distance-to-home, `insideGeofence`, …

### 4. Dual path mạng

```text
POST location
   │
   ├─ 1) WiFi HTTPClient  → OK? done
   └─ 2) SIM7680C HTTP    → fallback 4G
         (ép http:// trên modem — tránh TLS handshake fail)
```

### 5. Geofencing

- Lưu mốc **HOME** trên flash  
- **Haversine** → khoảng cách mét  
- Radius cấu hình (vd 50m) → flag `insideGeofence` lên server  
- Server / web có thể alert khi ra ngoài vùng an toàn  

### 6. Offline config UX

`WiFiManager` + `webserver` captive portal: SĐT khẩn, home, WiFi, URL tracking — user field setup, dev không flash từng máy.

---

## Sơ đồ tổng thể

```text
                 ┌──────────────────────────────────────────┐
                 │              ESP32-S3 Firmware           │
                 │  GPS · AssistNow · Geofence · Storage    │
                 │  Button/SOS · Buzzer · LED · WiFi portal │
                 │  SIM7680C (SMS / Call / HTTP)            │
                 └─────────────┬────────────▲───────────────┘
                       POST /update    config portal
                               │            │
               ┌───────────────▼────────────┴───────────────┐
               │  Cloudflare Worker (KV)  OR  selfhost-relay │
               │  /update  /api/devices  /api/location       │
               │  /api/history  /api/geolocate               │
               └───────────────┬────────────────────────────┘
                               │
               ┌───────────────▼────────────────────────────┐
               │  webtool / Tracking_page (Leaflet map)     │
               │  Landing_page (bán hàng + deep-link map)   │
               └────────────────────────────────────────────┘
```

---

## Cấu trúc repo

```text
esp32_sim_neo10/
├── src/
│   ├── main.cpp              # boot · create tasks
│   ├── GPS/ · assistnow/ · geofencing/
│   ├── DATAEG/SIM7680C.*     # AT command modem
│   ├── tracking/             # adaptive POST + ConnectionManager
│   ├── button/ · buzzer/
│   ├── WiFiManager/ · webserver/
│   ├── Storage/              # LittleFS config
│   ├── signal/               # CSQ / RSSI monitor
│   └── network_location/     # fallback netloc
├── lib/Config/
├── platformio.ini            # LilyGO T-Display-S3 · Arduino 3.1.1
├── cloudflare/               # Worker + wrangler + KV
├── selfhost-relay/           # Node relay đơn giản (TLS-friendly cho SIM)
├── webtool/                  # React map source (Webpack)
└── docs/
```

---

## Build firmware

**Yêu cầu:** [PlatformIO](https://platformio.org/) · board ESP32-S3 có PSRAM khuyến nghị.

```bash
pio run -e nodemcu-32s3-dev
pio run -e nodemcu-32s3-dev -t upload
pio device monitor -b 115200
```

Lib chính: TinyGPSPlus · ArduinoJson · ESPAsyncWebServer · AsyncTCP · Adafruit GFX/SSD1306.

---

## Backend nhanh

### Cloudflare Workers

```bash
cd cloudflare
npm install
npx wrangler login
npx wrangler kv:namespace create "TRACKER_DATA"
# dán id vào wrangler.toml
npx wrangler deploy
npx wrangler tail   # xem log POST từ thiết bị
```

Firmware tracking URL ví dụ: `https://gps-tracker.<you>.workers.dev/update`

### Self-host relay (SIM bắt TLS dễ hơn `workers.dev`)

```bash
cd selfhost-relay
npm start
# PORT=8787  RELAY_STORE_PATH=./data/relay-store.json
```

Chi tiết: [`cloudflare/README.md`](./cloudflare/README.md) · [`selfhost-relay/README.md`](./selfhost-relay/README.md).

---

## Web map (dev)

```bash
cd webtool
npm install
# TRACKER_API_BASE=https://your-api.example.com
npm run dev
```

Production map: repo [`Tracking_page`](https://github.com/ThanhVu220809/Tracking_page).

---

## Logic đáng đọc trong source

1. **`src/button/button.cpp`** — state machine SOS (double / hold / cancel)  
2. **`src/tracking/tracking.cpp`** — adaptive interval + WiFi→SIM failover  
3. **`src/geofencing/geofencing.cpp`** — Haversine + radius  
4. **`src/DATAEG/SIM7680C.cpp`** — AT SMS/call/HTTP production-hardened  
5. **`src/assistnow/`** — A-GPS bootstrap  
6. **`cloudflare/worker.js`** — edge ingest + history keys `HISTORY:<id>:<ts>`

---

## An toàn & field notes

- Số khẩn / WiFi lưu LittleFS — không hard-code production secret vào git  
- Khi SOS: ưu tiên modem cho SMS/call, không spam tracking  
- SIM path dùng HTTP plain khi cần (modem TLS hạn chế); terminate TLS ở reverse proxy self-host  
- Geofence chỉ reliable khi GPS fix tốt — UI map hiện `locSource` / accuracy  

---

## License / origin

Fork phát triển từ upstream [`2289thanhvu/esp32_sim_neo10`](https://github.com/2289thanhvu/esp32_sim_neo10) — BA.SEW product stack (landing + tracking + commerce).

---

<p align="center">
  <strong>One button. Real location. Family notified.</strong><br/>
  ESP32-S3 · FreeRTOS · 4G · Cloudflare · Leaflet
</p>
