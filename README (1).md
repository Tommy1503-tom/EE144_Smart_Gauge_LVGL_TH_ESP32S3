# EE144 Smart Gauge (LVGL) — สถานีวัดอากาศ + ควบคุมรีเลย์

ปรับปรุงจากโปรเจกต์ `EE144_Weather_Relay_Monitor` ให้เป็นหน้าจอแบบ **Smart Gauge** ด้วย **LVGL 8.3** บนบอร์ด **ESP32-2432S028 (CYD)**
รับค่าเซนเซอร์ผ่าน **MQTT** แสดงเป็นเกจเข็ม/กราฟ/สวิตช์รีเลย์ภาษาไทย พร้อม **บันทึกลง Google Sheets** และ **รายงาน/แจ้งเตือนผ่าน Telegram Bot**

> **สถานะการทดสอบ:** ตรรกะทั้งหมดทดสอบบนเครื่องจำลอง (คอมไพล์กับซอร์ส LVGL 8.3.11 จริง, เรนเดอร์หน้าจอ, จำลองการแตะ, จำลอง HTTP/Google Apps Script)
> **ยังไม่ได้ทดสอบบนบอร์ดจริง, กับ Google/Telegram จริง** — ถ้าพบปัญหา ดูหัวข้อ [แก้ปัญหา](#แก้ปัญหา)

---

## 1. ฟีเจอร์

**หน้าจอ 4 แท็บ** (แตะแท็บด้านล่าง หรือปัดซ้าย/ขวา)

| แท็บ | เนื้อหา |
|---|---|
| **มาตรวัด** | เกจเข็ม อุณหภูมิ + ความชื้น พร้อมแถบสีโซน, สถานะ (เช่น สบาย/ร้อน), ค่าต่ำสุด/สูงสุด |
| **อากาศ** | เกจดัชนีความร้อน + แถบความกดอากาศ + อุณหภูมิ BMP |
| **กราฟ** | กราฟเส้นไล่สีย้อนหลัง 5 นาที เลือกดู 5 ค่า (อุณหภูมิ/ความชื้น/ความร้อน/ความกด/BMP) แกนปรับช่วงอัตโนมัติ |
| **รีเลย์** | การ์ด 4 ตัว แตะที่ใดก็ได้บนการ์ดหรือสวิตช์เพื่อ เปิด/ปิด |

**Smart features**
- สีเกจ/ข้อความสถานะเปลี่ยนตามโซน (ดัชนีความร้อนใช้เกณฑ์ NOAA), เข็มเคลื่อนแบบ animation
- เก็บ MIN/MAX (กดค้างที่การ์ดเกจ = รีเซ็ต)
- ข้อมูลขาดเกิน 30 วินาที → เกจเป็นสีเทา "ไม่มีข้อมูล"
- **ตัดค่าผิดปกติ**: อุณหภูมิ (อุณหภูมิ/ดัชนีความร้อน/BMP) **เกิน 100 °C** และความชื้น **เกิน 100 %** ถูกทิ้งทันที ไม่แสดงในเกจ กราฟ ค่าต่ำสุด/สูงสุด และไม่ถูกส่งขึ้น Google Sheets/Telegram
- แปลงความดันหน่วย Pa → hPa อัตโนมัติ
- รีเลย์ซิงก์สถานะกับ MQTT (ถ้า Node-RED เปลี่ยน สวิตช์จะตามเอง); MQTT ล่มจะแจ้งและสวิตช์เด้งกลับ
- WiFi/MQTT และ HTTPS รันใน task แยก (core 0) → จอ/ทัชไม่ค้าง
- แถบสถานะ: WiFi (สีตามสัญญาณ) · MQTT · ข้อมูล · ไอคอนอัปโหลด (Sheets) · ไอคอนกระดิ่ง (Telegram)
  (เทา = ปิด/ยังไม่ตั้งค่า, เหลือง = รอผล, เขียว = ปกติ, แดง = ผิดพลาด)

**Cloud**
- **Google Sheets**: บันทึกทุก 60 วินาที (แถวแรกทันทีที่มีข้อมูล), เก็บค้างสูงสุด 60 รายการเมื่อเน็ตหลุดแล้วส่งย้อนหลัง, นับว่าสำเร็จเมื่อสคริปต์ตอบ `"ok":true` เท่านั้น, แจ้งสาเหตุที่ล้มเหลว (รหัสลับ/สิทธิ์/สคริปต์/เน็ต) บนจอและ Serial
- **Telegram**: รายงานค่าทุก 30 นาที, แจ้งเตือนเมื่อเกินเกณฑ์ + แจ้งเมื่อกลับสู่ปกติ, แจ้งเมื่อไม่มีข้อมูลเซนเซอร์/MQTT หลุด, คำสั่ง `/status` `/help` (ตอบเฉพาะแชตที่กำหนด)

---

## 2. ฮาร์ดแวร์และไลบรารี

- บอร์ด **ESP32-2432S028 (CYD)**: ILI9341 320×240 + ทัช XPT2046 (ESP32 Arduino core 3.x)
- MQTT broker (ค่าเริ่มต้น `192.168.1.106:1883`) และ Node-RED/เซนเซอร์ที่ publish ค่าเข้ามา

ติดตั้งผ่าน Library Manager:

| ไลบรารี | เวอร์ชัน |
|---|---|
| `lvgl` | **8.3.11** (ห้ามใช้ v9) |
| `TFT_eSPI` (Bodmer) | ล่าสุด + ใช้ `User_Setup.h` ที่แนบ |
| `PubSubClient` | ≥ 2.8 |
| `XPT2046_Touchscreen` (Paul Stoffregen) | ล่าสุด |

---

## 3. โครงสร้างไฟล์

```
EE144_Smart_Gauge_LVGL_TH/
├── EE144_Smart_Gauge_LVGL_TH.ino   โปรแกรมหลัก (ตั้ง WiFi/MQTT ที่ต้นไฟล์)
├── cloud_config.h                  ตั้งค่า Google Sheets + Telegram + เกณฑ์แจ้งเตือน  ← แก้ที่นี่
├── lv_conf.h                       ตั้งค่า LVGL  → ต้องวางที่ Documents/Arduino/libraries/
├── User_Setup.h                    ตั้งค่า TFT_eSPI → แทนที่ใน libraries/TFT_eSPI/
├── thai_text.h                     ข้อความไทยที่จัดรูปสระ/วรรณยุกต์แล้ว (TH_xxx)  ┐ ต้องคัดลอก
├── thai_font_14.c / _16.c / _20.c  ฟอนต์ Sarabun แปลงเป็น LVGL                    ┘ ทั้ง 4 ไฟล์ด้วยกัน
├── google_apps_script/Code.gs      สคริปต์ฝั่ง Google (วางใน Apps Script)
├── tools/build_thai_fonts.py       สร้าง thai_text.h + thai_font_*.c ใหม่ (เมื่อต้องการแก้ข้อความไทย)
├── SETUP_CLOUD.txt                 คู่มือตั้งค่า Sheets/Telegram แบบละเอียด
└── Sarabun-OFL.txt                 สัญญาอนุญาตฟอนต์
```

---

## 4. เริ่มต้นใช้งาน

1. ติดตั้งไลบรารีตามหัวข้อ 2
2. คัดลอก **`lv_conf.h`** ไปที่ `Documents\Arduino\libraries\lv_conf.h` (วางข้างโฟลเดอร์ `lvgl` ไม่ใช่ข้างใน) และแทนที่ **`User_Setup.h`** ใน `libraries\TFT_eSPI\`
3. คัดลอก **ทั้งโฟลเดอร์สเก็ตช์** (ชื่อโฟลเดอร์ต้องตรงกับชื่อ `.ino`)
4. แก้ค่าที่ต้นไฟล์ `.ino`: `WIFI_SSID`, `WIFI_PASSWORD`, `MQTT_SERVER`, ค่าสอบเทียบทัช (`TOUCH_MIN/MAX_X/Y`)
5. เลือกบอร์ด ESP32 Dev Module แล้วอัปโหลด — ถ้ายังไม่ตั้ง `cloud_config.h` ฟีเจอร์ Cloud จะปิดเองและบอร์ดทำงานปกติ
6. เปิด Serial Monitor (115200) ดูข้อความ `[BOOT]` `[MQTT]` `[SHEETS]` `[TG]`

> สเก็ตช์มีตัวตรวจ `lv_conf.h` ตอนคอมไพล์ — ถ้าใช้ไฟล์ผิด จะขึ้น `#error ... lv_conf.h ผิดไฟล์` (กันจอดับ/ค้างเพราะหน่วยความจำ LVGL ไม่พอ)

---

## 5. MQTT

Subscribe: `esp32/EE144/#`

| Topic | ความหมาย | ตัวอย่าง payload |
|---|---|---|
| `esp32/EE144/temperature` | อุณหภูมิ °C | `31.2` หรือ `{"temperature":31.2}` |
| `esp32/EE144/humidity` | ความชื้น % | `62` |
| `esp32/EE144/Heatindex` | ดัชนีความร้อน °C | `36.5` |
| `esp32/EE144/pressbmp` | ความกดอากาศ (hPa หรือ Pa) | `1012.3` |
| `esp32/EE144/tempbmp` | อุณหภูมิ BMP °C | `31.8` |
| `esp32/EE144/output1` … `output4` | คำสั่ง/สถานะรีเลย์ (บอร์ด publish) | `on` / `off` |

บอร์ดรับค่า `on/off/1/0/true/false` (ไม่สนตัวพิมพ์) เพื่อซิงก์สถานะ

---

## 6. ตั้งค่า Google Sheets (สรุป)

รายละเอียดเต็มอยู่ใน `SETUP_CLOUD.txt`

1. สร้าง Google Sheet → ส่วนขยาย → **Apps Script** (เปิดจากในชีต) วาง `google_apps_script/Code.gs` แก้ `SECRET`
2. เลือกฟังก์ชัน `authorizeOnce` → **Run** → อนุญาตสิทธิ์
3. **Deploy → New deployment → Web app**: *Execute as* = **Me**, *Who has access* = **Anyone** → คัดลอก URL (ลงท้าย `/exec`, ต้องไม่มี `/u/0/`)
4. ใส่ `SHEETS_URL` และ `SHEETS_SECRET` (ต้องตรงกับ `SECRET`) ใน `cloud_config.h`
5. ทดสอบใน **Incognito**: `URL?ping=1&key=รหัสลับ` ต้องได้ `{"ok":true,...}`; `URL?test=1&key=รหัสลับ` เพิ่มแถวทดสอบ
6. แก้สคริปต์ภายหลังทุกครั้ง ต้อง **Deploy → Manage deployments → Edit → New version**

คอลัมน์ในชีต "Data": เวลา, อุณหภูมิ, ความชื้น, ดัชนีความร้อน, ความกดอากาศ, อุณหภูมิ BMP, รีเลย์ 1–4, WiFi RSSI (ค่าที่ถูกตัดทิ้งหรือไม่มีข้อมูลเป็นช่องว่าง)

## 7. ตั้งค่า Telegram (สรุป)

1. คุยกับ **@BotFather** → `/newbot` → ได้ **Token**
2. ส่งข้อความหาบอท แล้วเปิด `https://api.telegram.org/bot<TOKEN>/getUpdates` ดู `"chat":{"id":...}` (กลุ่มเป็นเลขติดลบ)
3. ใส่ `TG_BOT_TOKEN`, `TG_CHAT_ID` ใน `cloud_config.h`

เกณฑ์แจ้งเตือนเริ่มต้น (แก้ได้ใน `cloud_config.h`, ใส่ `ALERT_OFF` เพื่อปิดข้อนั้น):

| รายการ | ค่าเริ่มต้น |
|---|---|
| อุณหภูมิสูง | > 35 °C |
| ความชื้น | > 85 % หรือ < 30 % |
| ดัชนีความร้อน | > 41 °C |
| ความกดอากาศต่ำ | < 1000 hPa |
| ไม่มีข้อมูลเซนเซอร์ | เกิน 5 นาที |
| MQTT หลุด | เกิน 2 นาที |
| รายงานตามรอบ | ทุก 30 นาที |

---

## 8. ภาษาไทยบนจอ (LVGL ไม่มีระบบจัดรูปอักษรไทย)

LVGL วางสระ/วรรณยุกต์ที่ซ้อนกัน (เช่น "ชื้น", "ปิด", "ต่ำ") ไม่ถูก โปรเจกต์นี้จึงจัดรูปตัวอักษรล่วงหน้าด้วย HarfBuzz แล้วฝังรูปที่ปรับตำแหน่งแล้วลงในฟอนต์ Sarabun

- **ห้ามพิมพ์ภาษาไทยลงในสตริงที่แสดงบนจอตรงๆ** — ให้ใช้มาโคร `TH_...` จาก `thai_text.h`
- ข้อความที่ส่งไป Telegram ไม่ผ่าน LVGL จึงเป็นไทยธรรมดาได้
- เพิ่ม/แก้ข้อความ: แก้ตาราง `TEXTS` ใน `tools/build_thai_fonts.py` แล้วรัน
  ```
  pip install fonttools uharfbuzz
  npm i lv_font_conv
  python3 build_thai_fonts.py Sarabun-Medium.ttf <โฟลเดอร์สเก็ตช์>
  ```
- `thai_text.h` และ `thai_font_*.c` ต้องมาจากการสร้างครั้งเดียวกัน (มีรหัส `THAI_BUILD_ID` ตรวจให้ ถ้าไม่ตรงจะขึ้น `#error` หรือเตือนใน Serial ตอนบูต)

---

## 9. แก้ปัญหา

| อาการ | สาเหตุที่พบบ่อย | วิธีแก้ |
|---|---|---|
| `#error ... lv_conf.h ผิดไฟล์` | ใช้ `lv_conf.h` ของ LVGL มาตรฐาน/ไฟล์เก่า | วางไฟล์ที่แนบไว้ที่ `libraries/lv_conf.h` แล้วรีสตาร์ท IDE |
| `lv_tick_inc was not declared` | `lv_conf.h` ตั้ง `LV_TICK_CUSTOM 1` | ใช้สเก็ตช์รุ่นนี้ (รองรับทั้งสองแบบแล้ว) |
| `TH_T_SH_OK not declared` / `#error thai_text.h เป็นรุ่นเก่า` | คัดลอกไฟล์ไทยไม่ครบ/ไม่ตรงชุด | คัดลอก `thai_text.h` + `thai_font_14/16/20.c` พร้อมกัน (หรือใช้ไฟล์ zip) |
| ภาษาไทยเป็นกล่องว่าง | `thai_font_*.c` ไม่ตรงกับ `thai_text.h` | ดู Serial `[BOOT] !!! thai_font_*.c ไม่ตรง...` แล้วคัดลอกทั้ง 4 ไฟล์ชุดเดียวกัน |
| จอไม่ขึ้น/ดับ/กะพริบ | `lv_conf.h` ผิด, ไฟไม่พอ (brownout), `User_Setup.h` | ดู `Reset reason` และ `[BOOT]` ใน Serial; เห็นข้อความ "EE144 SMART GAUGE starting..." = จอใช้ได้ |
| สีเพี้ยน/กลับด้าน | ค่าใน `User_Setup.h` | ปรับ `TFT_INVERSION_ON` / `TFT_RGB_ORDER`; ลอง `ILI9341_DRIVER` |
| แตะรีเลย์ไม่ติด | ทัชไม่ตรง/MQTT ออฟไลน์ | Serial: `[TOUCH]` `[RELAY] ... (mqtt=?)` `[PUB]` |
| Sheets: ขึ้นหน้า **ล็อกอิน** (`accounts.google.com`) | Web app ยังไม่เป็น Anyone / ไม่ได้ออก New version / URL มี `/u/1/` / บัญชีองค์กรบล็อก | ตั้ง Anyone → New version; ทดสอบใน Incognito; ใช้บัญชี `@gmail.com` |
| Sheets: รหัสลับไม่ตรงกัน | `SHEETS_SECRET` ≠ `SECRET` | แก้ให้ตรงทุกตัวอักษร แล้ว New version |
| Sheets: สคริปต์ผิดพลาด | สร้างสคริปต์นอกชีต | ใส่ `SPREADSHEET_ID` ใน `Code.gs` |
| `[HTTPS] หน่วยความจำไม่พอ` | heap ไม่พอสำหรับ TLS (~45 KB) | แจ้งค่า `free/largest` จาก Serial เพื่อปรับต่อ |

---

## 10. ข้อควรระวังด้านความปลอดภัย

- `cloud_config.h` มี Token และรหัสลับ — **ห้ามโพสต์สาธารณะ**
- HTTPS ใช้ `setInsecure()` (เข้ารหัสแต่ไม่ตรวจใบรับรองเซิร์ฟเวอร์) เพื่อความง่าย; ต้องการเข้มงวดขึ้นให้ใช้ `setCACert(...)` ในฟังก์ชัน `httpsRequest()`
- WiFi SSID/รหัสผ่านอยู่ในโค้ดตามโปรเจกต์เดิม

## 11. เครดิตและสัญญาอนุญาต

- [LVGL](https://lvgl.io) (MIT) · [TFT_eSPI](https://github.com/Bodmer/TFT_eSPI) · [PubSubClient](https://github.com/knolleary/pubsubclient) · [XPT2046_Touchscreen](https://github.com/PaulStoffregen/XPT2046_Touchscreen)
- ฟอนต์ **Sarabun** © The Sarabun Project Authors — SIL Open Font License 1.1 (ดู `Sarabun-OFL.txt`)
