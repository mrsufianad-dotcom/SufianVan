# ชุดติดตั้งแอปพลิเคชันมือถือ Android: Sufian Van Service South TH

ชุดไฟล์นี้ถูกจัดเตรียมไว้สำหรับนำแอป **ระบบออกใบเสนอราคา ใบแจ้งหนี้ และใบเสร็จรับเงิน (2 ภาษา ไทย-อังกฤษ)** ไปติดตั้งและใช้งานบนมือถือ Android ได้ทั้ง 2 รูปแบบ:
1. **ติดตั้งเป็นแอป Android ทันทีผ่าน Chrome (PWA Standalone App — แนะนำและง่ายที่สุด)**
2. **แพ็กเป็นไฟล์ APK / Android App Bundle (.aab) ด้วย Trusted Web Activity (TWA / Bubblewrap)**

---

## ไฟล์ในชุดนี้
- `index.html` — ตัวแอปพลิเคชันเต็มรูปแบบ (บันทึกข้อมูลอัตโนมัติ, ค่าเริ่มต้น & โลโก้ถาวร, ป๊อปอัปปฏิทิน 2 ภาษา, หลายสกุลเงิน THB/MYR/SGD/USD, พิมพ์ A4, บันทึก PNG และบันทึก PDF) พร้อมระบบลงทะเบียน Service Worker สำหรับโหมดแอป Android
- `manifest.json` — Web App Manifest สำหรับตั้งชื่อแอป สีธีม และไอคอนบนหน้าจอโฮมของ Android
- `sw.js` — Service Worker สำหรับแคชไฟล์แอปให้เปิดใช้งานเร็วและรองรับการทำงานออฟไลน์เมื่อโฮสต์บน HTTPS
- `icon-192.png` และ `icon-512.png` — ไอคอนแอปขนาด 192×192 และ 512×512 px
- `twa-manifest.json` — ไฟล์ตั้งค่าเริ่มต้นสำหรับสร้างโปรเจกต์ Android (APK / AAB) ด้วย Bubblewrap (`@bubblewrap/cli`)

---

## วิธีที่ 1: ติดตั้งบน Android ผ่าน Google Chrome (PWA — ไม่ต้องเขียนโค้ดเพิ่ม)

> **ข้อสำคัญ:** เบราว์เซอร์จะอนุญาตให้ติดตั้งเป็นแอปและเปิดใช้งาน Service Worker ได้เมื่อเปิดผ่าน **HTTPS** (หรือ `localhost` ในช่วงทดสอบ)

1. อัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้ (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`) ขึ้นเว็บโฮสติ้งที่มี SSL (`https://...`) เช่น GitHub Pages, Cloudflare Pages, Netlify หรือ Vercel
2. เปิดลิงก์นั้นบนมือถือ Android ด้วยแอป **Google Chrome** (แนะนำให้เปิดลิงก์โดยตรง ไม่เปิดผ่าน iframe ของ Google Sites เพื่อให้สิทธิ์จัดเก็บข้อมูลและติดตั้งแอปทำงานเต็มที่)
3. แตะเมนูจุดสามจุด `⋮` มุมขวาบนของ Chrome แล้วเลือก **"ติดตั้งแอป" (Install app)** หรือ **"เพิ่มไปยังหน้าจอหลัก" (Add to Home screen)**
4. จะได้ไอคอนแอป **Sufian Van** บนหน้าจอหลัก เปิดใช้งานแบบเต็มจอ (Standalone) ไม่มีแถบที่อยู่ของเบราว์เซอร์ และบันทึกข้อมูล/ค่าเริ่มต้น/โลโก้ลงเครื่องอัตโนมัติ

---

## วิธีที่ 2: สร้างไฟล์ APK / AAB สำหรับติดตั้งหรืออัปโหลดขึ้น Play Console (TWA / Bubblewrap)

หากต้องการไฟล์ `.apk` เพื่อส่งติดตั้งให้เครื่อง Android โดยตรงหรือเผยแพร่บน Google Play:

1. ติดตั้ง Node.js และ JDK บนเครื่องคอมพิวเตอร์ จากนั้นติดตั้ง Bubblewrap CLI:
   ```bash
   npm install -g @bubblewrap/cli
   ```
2. แก้ไขค่า `"host"`, `"startUrl"`, `"iconUrl"`, `"maskableIconUrl"` และ `"webManifestUrl"` ในไฟล์ `twa-manifest.json` ให้ชี้ไปยังโดเมน HTTPS จริงของคุณ
3. รันคำสั่งสร้างโปรเจกต์และไฟล์ APK/AAB:
   ```bash
   bubblewrap init --manifest=https://YOUR-DOMAIN/manifest.json
   bubblewrap build
   ```
4. จะได้ไฟล์ `app-release-signed.apk` และ `app-release-bundle.aab` สำหรับติดตั้งบนเครื่อง Android หรือส่งขึ้น Google Play Console

---

## ข้อควรระวังสำคัญบน Android
- หลีกเลี่ยงการเปิดผ่าน **โหมดไม่ระบุตัวตน (Incognito)** เพราะ Android Chrome จะล้างข้อมูลเมื่อปิดหน้าต่าง
- ในการตั้งค่าแอป **Sufian Van** บนมือถือ (Settings > Apps > Sufian Van > Storage) ให้หลีกเลี่ยงการกด **Clear storage / ล้างข้อมูล** หากยังไม่ต้องการลบประวัติบิลและโลโก้เริ่มต้น
