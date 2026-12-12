# MinVol — ชุดไฟล์ PWA และคู่มือสร้างไฟล์ Android APK

ชุดไฟล์นี้พร้อมใช้งานเป็น **Progressive Web App (PWA)** บนทั้ง Android และ iOS และเตรียมไฟล์ตั้งค่าสำหรับแพ็กเกจเป็น **Android APK** เรียบร้อยแล้ว

## โครงสร้างไฟล์ในชุด
- `index.html` — ตัวแอป MinVol เวอร์ชันล่าสุด (Mobile-First, Inline SVG Icons & Charts, RIR-Adjusted Epley e1RM, IndexedDB Auto-save)
- `manifest.webmanifest` — ไฟล์กำหนดค่า Web App Manifest (ชื่อแอป ไอคอน โหมดเต็มจอ Standalone)
- `sw.js` — Service Worker สำหรับแคชไฟล์และรองรับการใช้งานออฟไลน์
- `icons/icon-192.png`, `icons/icon-512.png` — ไอคอนแอปมาตรฐาน Maskable PNG
- `capacitor.config.json`, `package.json` — ไฟล์ตั้งค่าสำหรับสร้างโปรเจกต์ Android APK ด้วย Capacitor

---

## วิธีที่ 1: ติดตั้งเป็น PWA บนมือถือทันที (แนะนำ — ง่ายที่สุด ใช้งานได้ทั้ง Android & iOS)
1. นำไฟล์ทั้งหมดในโฟลเดอร์นี้ไปอัปโหลดบนโฮสต์ฟรีที่เป็น HTTPS เช่น **GitHub Pages**, **Netlify Drop (app.netlify.com/drop)** หรือ **Cloudflare Pages**
2. **บน Android (Chrome)**: เปิดลิงก์เว็บ → กดปุ่ม **"ติดตั้งแอปลงเครื่อง (Install PWA)"** หรือกดเมนู 3 จุด → **"Add to Home screen / Install app"**
3. **บน iPhone (Safari)**: เปิดลิงก์เว็บ → กดปุ่ม **Share (แชร์)** → **"Add to Home Screen (เพิ่มไปยังหน้าจอโฮม)"**

---

## วิธีที่ 2: สร้างไฟล์ `.apk` โดยไม่ต้องติดตั้ง Android Studio (ผ่าน PWABuilder)
1. อัปโหลดชุดไฟล์นี้ขึ้นโฮสต์ HTTPS (เช่น Netlify Drop หรือ GitHub Pages)
2. ไปที่ [https://www.pwabuilder.com/](https://www.pwabuilder.com/) แล้ววาง URL ของคุณ
3. กด **Package for Stores → Android → Generate Package** จะได้ไฟล์ `.apk` (และ `.aab`) พร้อมติดตั้งบน Android ทันที

---

## วิธีที่ 3: สร้างไฟล์ `.apk` บนเครื่องคอมพิวเตอร์ด้วย Capacitor + Android Studio
ต้องมี Node.js และ Android Studio (Android SDK) ติดตั้งบนเครื่องก่อน:
```bash
npm run android:init
npm run android:sync
npm run android:open
```
เมื่อ Android Studio เปิดขึ้นมา ให้เลือกเมนู **Build → Build Bundle(s) / APK(s) → Build APK(s)** จะได้ไฟล์ `.apk` ในโฟลเดอร์ `android/app/build/outputs/apk/debug/`

---

## หมายเหตุเรื่องการใช้งานออฟไลน์
- ข้อมูลการฝึกทั้งหมดจัดเก็บในเครื่องผ่าน **IndexedDB** (พร้อม `localStorage` สำรอง) ไม่ส่งออกนอกเครื่อง
- **100% Offline Zero-Network**: ไม่มีสคริปต์ CSS หรือฟอนต์ภายนอก (0 External Requests) สามารถเปิดไฟล์ `index.html` หรือใช้งานผ่าน PWA/APK ได้ทันทีแม้ปิดอินเทอร์เน็ต 100%
