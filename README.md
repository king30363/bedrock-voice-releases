# Bedrock Voice

Voice chat ตามระยะ (proximity voice chat) สำหรับ **Minecraft Bedrock Dedicated Server (BDS)**
พัฒนาโดย Kunakorn Kongpradit (Ginger)

### [⬇️ ดาวน์โหลดเวอร์ชันล่าสุด](../../releases/latest) · [💬 Discord: ช่วยเหลือและสนับสนุน](https://discord.gg/3xYqVTwD3F)

*English below*

---

## ความสามารถ

- 🔊 เสียงดัง-เบาตามระยะในเกม และแยกซ้าย/ขวาตามทิศที่หันหน้า
- 🎤 ไอคอนไมค์เหนือหัวผู้เล่น และสถานะไมค์ของตัวเองเหนือ hotbar
- 🧹 กรองเสียงรบกวนด้วย AI (RNNoise)
- 📻 วิทยุสำหรับ Admin พูดแล้วทุกคนได้ยินทุกระยะ
- 🌐 ภาษาไทยและอังกฤษ ทั้งโปรแกรม หน้าเว็บ และในเกม
- 🔒 ยืนยันตัวตนด้วยรหัส 6 หลักจากในเกม
- 🪟 ติดตั้งง่าย ตั้งค่าในหน้าต่างเดียว ไม่ต้องลงโปรแกรมอื่นเพิ่ม

## สิ่งที่ต้องมี

- **Windows 10 หรือ 11 (64-bit)** เครื่องเดียวกับที่รัน BDS
- **Minecraft Bedrock Dedicated Server** 1.21.100 ขึ้นไป และต้องเคยเปิด BDS อย่างน้อยหนึ่งครั้ง
  (ใช้กับ Realm หรือโลก single player ไม่ได้)
- ผู้เล่นต้องเข้าถึง IP ของเครื่องเซิร์ฟได้ เช่น ใช้ Radmin VPN วงเดียวกัน หรือเปิดพอร์ตผ่านอินเทอร์เน็ต
- ผู้เล่นใช้ **Chrome หรือ Edge** ได้ทั้งคอมพิวเตอร์และมือถือ

## ติดตั้ง (เจ้าของเซิร์ฟ)

1. ดาวน์โหลด `BedrockVoiceSetup-<เวอร์ชัน>.exe` จากหน้า [Releases](../../releases/latest)
2. ดับเบิลคลิกเพื่อติดตั้ง ถ้าขึ้น **"Windows protected your PC"** ให้กด **More info → Run anyway**
3. **ปิด BDS** ก่อน (พิมพ์ `stop`) แล้วในหน้าต่าง Bedrock Voice:
   1. เลือกโฟลเดอร์เซิร์ฟเวอร์ Minecraft (โปรแกรมค้นหาให้ หรือกด **เลือก...**)
   2. เลือก IP ที่ผู้เล่นใช้เข้าเซิร์ฟ
   3. เลือกภาษาในเกม
   4. กด **บันทึกและเริ่ม**
4. เปิด BDS ตามปกติ ถ้า Windows Firewall ถาม ให้กด **Allow**

พอร์ตที่ผู้เล่นต้องเข้าถึงได้: **19132 UDP** (เกม), **3000 TCP** (หน้าเว็บ), **40000 UDP และ TCP** (เสียง)

## ผู้เล่นเข้าห้องเสียง

1. เข้าเซิร์ฟและกดยอมรับการดาวน์โหลด resource pack
2. พิมพ์ `/voice:link` ในแชท จะได้รหัส 6 หลักและลิงก์
3. เปิดลิงก์ใน Chrome หรือ Edge ครั้งแรกจะมีคำเตือนความปลอดภัย ให้กด **Advanced → Proceed**
4. กรอกรหัส อนุญาตไมค์ แล้วเปิดแท็บค้างไว้ระหว่างเล่น

## คำสั่งในเกม

| คำสั่ง | ใช้ทำอะไร |
|---|---|
| `/voice:link` | ขอรหัสเข้าห้องเสียง |
| `/voice:lang th` / `en` | เปลี่ยนภาษาข้อความของตัวเอง |
| `/voice:admin add <ผู้เล่น>` | ให้สิทธิ์ใช้วิทยุ (เฉพาะ OP) |
| `/voice:admin remove <ผู้เล่น>` | ถอนสิทธิ์ใช้วิทยุ (เฉพาะ OP) |
| `/voice:admin list` | ดูรายชื่อ Admin |

## อัปเดต

ดาวน์โหลดเวอร์ชันใหม่จาก [Releases](../../releases/latest) แล้วติดตั้งทับได้เลย การตั้งค่าเดิมยังอยู่ครบ

## มีปัญหาหรือข้อเสนอแนะ

ถามได้ที่ [Discord](https://discord.gg/3xYqVTwD3F) แนบข้อมูลเหล่านี้มาด้วยจะช่วยได้เร็วขึ้น:
- เวอร์ชันของ Bedrock Voice (ด้านล่างของหน้าต่างโปรแกรม) และเวอร์ชันของ BDS
- ข้อความใน "บันทึกของเซิร์ฟเวอร์เสียง" ในหน้าต่างโปรแกรม
- บรรทัดที่ขึ้นต้นด้วย `[voice]` ในหน้าต่าง BDS

คู่มือฉบับเต็มอยู่ในเมนู Start → **คู่มือ Bedrock Voice** หลังติดตั้ง

---

# English

Proximity voice chat for **Minecraft Bedrock Dedicated Server (BDS)**, by Kunakorn Kongpradit (Ginger).

### [⬇️ Download the latest version](../../releases/latest) · [💬 Discord: help and support](https://discord.gg/3xYqVTwD3F)

## Features

- 🔊 Voices get quieter with distance and come from the direction of the speaker
- 🎤 Mic icons above players' heads, and your own mic state above the hotbar
- 🧹 AI noise suppression (RNNoise)
- 📻 Admin radio that everyone hears at any distance
- 🌐 English and Thai in the app, the web page and the game
- 🔒 Players sign in with a 6-digit code from the game
- 🪟 Simple installer and one settings window; nothing else to install

## Requirements

- **Windows 10 or 11 (64-bit)** on the same PC as BDS
- **Minecraft Bedrock Dedicated Server** 1.21.100 or later, started at least once
  (Realms and single-player worlds are not supported)
- Players must be able to reach the server PC's IP, for example through the same Radmin VPN network or open ports
- Players use **Chrome or Edge** on a computer or phone

## Install (server owner)

1. Download `BedrockVoiceSetup-<version>.exe` from [Releases](../../releases/latest).
2. Run it. If **"Windows protected your PC"** appears, click **More info → Run anyway**.
3. **Stop BDS** first (type `stop`), then in the Bedrock Voice window:
   1. Choose the Minecraft server folder (found automatically, or click **Browse...**)
   2. Choose the IP players use to join
   3. Choose the game language
   4. Click **Save and start**
4. Start BDS as usual. If Windows Firewall asks, click **Allow**.

Ports players must reach: **19132 UDP** (game), **3000 TCP** (web page), **40000 UDP and TCP** (audio).

## Players joining voice chat

1. Join the server and accept the resource pack download.
2. Type `/voice:link` in chat to get a 6-digit code and a link.
3. Open the link in Chrome or Edge. The first time, click **Advanced → Proceed** on the security warning.
4. Enter the code, allow the microphone, and keep the tab open while playing.

## Commands

| Command | What it does |
|---|---|
| `/voice:link` | Get a code to join voice chat |
| `/voice:lang th` / `en` | Change your own message language |
| `/voice:admin add <player>` | Allow a player to use the radio (OP only) |
| `/voice:admin remove <player>` | Remove radio permission (OP only) |
| `/voice:admin list` | List voice admins |

## Updating

Download the new version from [Releases](../../releases/latest) and install it over the old one. Your settings are kept.

## Problems or ideas

Ask on [Discord](https://discord.gg/3xYqVTwD3F). Include:
- The Bedrock Voice version (bottom of the app window) and the BDS version
- The text in "Voice server log" in the app window
- Lines starting with `[voice]` in the BDS window

The full user guide is in the Start menu → **Bedrock Voice user guide** after installing.
