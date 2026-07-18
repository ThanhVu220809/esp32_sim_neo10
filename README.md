# BA.SEW Firmware

### ESP32-S3 · SOS khẩn cấp · GPS realtime · 4G LTE · FreeRTOS

<p align="center">
  <img src="https://img.shields.io/badge/ESP32--S3-E7352C?style=for-the-badge&logo=espressif&logoColor=white" alt="ESP32" />
  <img src="https://img.shields.io/badge/FreeRTOS-000000?style=for-the-badge" alt="FreeRTOS" />
  <img src="https://img.shields.io/badge/4G_LTE-SIM7680C-2563eb?style=for-the-badge" alt="4G" />
  <img src="https://img.shields.io/badge/PlatformIO-F5822A?style=for-the-badge&logo=platformio&logoColor=white" alt="PIO" />
  <img src="https://img.shields.io/badge/Cloudflare_Workers-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" alt="CF" />
</p>

<p align="center">
  <strong>Full-stack IoT:</strong> firmware · edge API · web map · landing bán hàng<br/>
  <a href="https://thanhvu220809.github.io/Tracking_page/">Live tracking map →</a>
</p>

---

## ✨ Một dòng

Thiết bị đeo/để cạnh người thân: **một nút SOS** → SMS + gọi điện tuần tự + chia sẻ toạ độ; hằng ngày **GPS tracking** lên cloud, xem trên web **không cần app**.

---

## 🛠️ Phần cứng

| | |
|--|--|
| **MCU** | ESP32-S3 · PSRAM · LittleFS |
| **Modem** | SIM7680C — SMS · voice · HTTP 4G |
| **Định vị** | GPS + **A-GPS AssistNow** (cold start nhanh) |
| **HMI** | Nút SOS · buzzer · LED status / NeoPixel |
| **Mạng phụ** | WiFi + captive portal cấu hình field |
| **Board** | LilyGO T-Display-S3 / devkit S3 tương thích |

---

## 🆘 SOS — logic tính mạng

<table>
<tr>
<td width="33%" align="center" valign="top">

### Double-click
SMS + gọi cascade  
**còi tắt** (im lặng)

</td>
<td width="33%" align="center" valign="top">

### Giữ 1–3 giây
SMS + gọi  
**+ buzzer hú SOS**

</td>
<td width="33%" align="center" valign="top">

### Giữ &gt; 3 giây
**Huỷ SOS**  
tắt còi · về bình thường

</td>
</tr>
</table>

**Khi SOS active**

- Tạm dừng tracking HTTP định kỳ → nhường modem cho khẩn cấp  
- **SMS fanout** tuần tự: CALL_1 → CALL_2 → CALL_3 → HOTLINE  
- Nội dung kèm **Google Maps link** + link web theo dõi  
- **Gọi cascade** đến khi có người nghe  

---

## 📡 Tracking thông minh

| Tình huống | Nhịp gửi toạ độ |
|------------|-----------------|
| Đang di chuyển | ~ **10 phút** / lần |
| Đứng yên | ~ **30 phút** / lần |
| Di chuyển đủ xa | tăng nhịp |
| Đang SOS | **pause** (ưu tiên thoại/SMS) |

**Dual path mạng**

```text
  Gửi vị trí
      │
      ├─ 1. WiFi  ──────────────► OK? xong
      │
      └─ 2. 4G SIM (fallback) ──► vẫn lên cloud khi mất WiFi
```

Payload mang: device id, lat/lng, geofence, khoảng cách nhà, trong/ngoài vùng an toàn, …

---

## 🏡 Geofencing

- Lưu mốc **HOME** trên flash thiết bị  
- Tính khoảng cách thực (**Haversine**) theo mét  
- Bán kính cấu hình (vd 50 m) → cờ `inside / outside`  
- Server & web map dùng flag để cảnh báo ra vùng  

---

## ⚙️ FreeRTOS — đa nhiệm thật

Không nhồi hết vào một vòng lặp. Các tiến trình song song:

| Tiến trình | Trách nhiệm |
|------------|-------------|
| **GPS** | NMEA liên tục · lat/lng · speed · HDOP · vệ tinh |
| **SIM init** | Power modem · mạng · PDP · HTTP |
| **Signal monitor** | CSQ 4G + RSSI WiFi |
| **Button** | Debounce · double / hold / long-hold |
| **LED** | Hiệu ứng theo trạng thái hệ thống |
| **Tracking** | Adaptive POST + failover |
| **Debug monitor** | Log định kỳ field-test |

---

## ☁️ Backend & map

```text
┌─────────────────────────────────────────────────────────┐
│                    ESP32-S3 DEVICE                      │
│         SOS · GPS · Geofence · Portal · 4G/WiFi         │
└──────────────────────────┬──────────────────────────────┘
                           │ POST /update
                           ▼
┌─────────────────────────────────────────────────────────┐
│  Cloudflare Workers + KV     hoặc     Self-host Node    │
│  last fix · history · device list · geolocate helper    │
└──────────────────────────┬──────────────────────────────┘
                           │ REST
                           ▼
┌─────────────────────────────────────────────────────────┐
│  Web map (Leaflet)  ·  Landing bán hàng (React)         │
│  github.io/Tracking_page                                │
└─────────────────────────────────────────────────────────┘
```

| Thành phần | Vai trò |
|------------|---------|
| **Cloudflare Worker** | Edge ingest, KV store, API map |
| **Self-host relay** | Node đơn giản — TLS-friendly cho modem SIM |
| **Web map** | Xem vị trí + lịch sử trên trình duyệt |
| **Captive portal** | Cấu hình SĐT / WiFi / URL **không reflash** |

---

## 🏗️ Công nghệ

| Lớp | Stack |
|-----|--------|
| Firmware | C/C++ · Arduino-ESP32 3.x · **FreeRTOS** · PlatformIO |
| GNSS | TinyGPSPlus · AssistNow A-GPS |
| Cellular | SIM7680C AT command (SMS · call · HTTP) |
| Local net | WiFi · Async web server · captive portal |
| Storage | LittleFS config JSON |
| Edge | Cloudflare Workers · KV |
| Alt backend | Node self-host relay |
| Frontend map | React · Leaflet · OpenStreetMap |
| Landing | React · Tailwind · VietQR checkout |

---

## 🌐 Hệ sinh thái product

| Repo | Việc |
|------|------|
| **Firmware (here)** | Não thiết bị + edge + source map |
| **[Tracking_page](https://github.com/ThanhVu220809/Tracking_page)** | Map production cho người thân |
| **[Landing_page](https://github.com/ThanhVu220809/Landing_page)** | Bán hàng · education · order |

```text
  Mua trên Landing  →  Đeo thiết bị  →  Mở Map trên web  →  SOS khi cần
```

---

## 🚀 Build & flash (dev)

Yêu cầu: [PlatformIO](https://platformio.org/) · board ESP32-S3 (PSRAM khuyến nghị)

```bash
pio run -e nodemcu-32s3-dev
pio run -e nodemcu-32s3-dev -t upload
pio device monitor -b 115200
```

Edge:

```bash
# Cloudflare
cd cloudflare && npx wrangler deploy

# hoặc self-host
cd selfhost-relay && npm start
```

---

## 🔒 Field notes

| | |
|--|--|
| Ưu tiên SOS | Modem dành cho SMS/call, tracking nhường đường |
| Cấu hình field | Portal local — không hard-code secret production |
| TLS modem | SIM path có thể HTTP plain; TLS terminate ở proxy/self-host |
| Geofence | Phụ thuộc GPS fix tốt — map hiện accuracy / source |

---

<p align="center">
  <strong>One button. Real location. Family notified.</strong><br/>
  <sub>ESP32-S3 · FreeRTOS · 4G · Cloudflare · Leaflet</sub>
</p>
