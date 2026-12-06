# Mustahkamlash Darsi (45 daqiqalik to'liq amaliyot) — Dars №010: Audio, video va YouTube (`<audio>`, `<video>`, `<iframe>`)

- **Modul:** 01-modul — HTML asoslari
- **Turi:** To'liq amaliy mustahkamlash darsi (yangi nazariya yo'q)
- **Davomiyligi:** 45 daqiqa
- **Maqsad:** `audio.mp3`, `video.mp4` va YouTube videosini `<audio>`, `<video>`, `<iframe>` orqali ulashni tayyor namunada mashq qilish.
- **Kerakli fayllar:** [amaliyot/index.html](./amaliyot/index.html), `amaliyot/media/` ichidagi ohang, rasm va video.

---

## 45 daqiqalik amaliy reja

### 1. Tezkor takrorlash va maqsad (0–5 daqiqa)
- O'tgan darsdagi 3 ta asosiy fikrni eslash:
  1. `<audio>` — musiqa pleyeri, `<video>` — mahalliy video oynasi, `<iframe>` — YouTube videosi uchun ramka.
  2. `controls` bo'lmasa tugmalar ko'rinmaydi.
  3. Fayl manzili `<source src="..." type="...">` ichida, YouTube manzili esa `<iframe src="...">` ichida yoziladi.
- O'quvchilarga [amaliyot/index.html](./amaliyot/index.html) namunasini ko'rsatib, o'z yangi HTML faylida har bir darajadagi **tayyor misol** va **o'z variantini yasash** qoidasini tushuntirish.

### 2. Mustaqil amaliyot: "Misol → Sening varianting" (5–35 daqiqa — 30 daqiqa)
*(O'quvchilar yakka yoki juftlikda ishlaydi; o'qituvchi zal bo'ylab yordam beradi.)*

- **1-daraja (Oson — 10 daqiqa):**
  - *Tayyor misol (Namuna):* `media/audio.mp3` faylli `index.html` dagi audio pleyer.
  - *Sening varianting:* O'quvchi audio sarlavhasi va izohini o'zi yoqtirgan mavzuga moslaydi; tez tugatsa `loop` qo'shib ko'radi.
- **2-daraja (O'rta — 10 daqiqa):**
  - *Tayyor misol (Namuna):* `media/video.mp4` faylli, poster rasmi va `controls` boshqaruvi bor video pleyer.
  - *Sening varianting:* O'quvchi kenglikni (`width`) o'zgartiradi va poster rasmini sahifada ko'radi.
- **3-daraja ("Yulduzcha" — 10 daqiqa, tez bitirganlar uchun):**
  - *Tayyor misol (Namuna):* `index.html` dagi YouTube `<iframe>` oynasi.
  - *Sening varianting:* O'quvchi `title`ni o'zgartiradi va ustoz bilan `<iframe>`ning `src` manzilini boshqa YouTube videosiga almashtiradi.

### 3. Juftlik tekshiruvi (35–42 daqiqa)
- O'quvchilar juftlikda audio, mahalliy video va YouTube pleyeri ishlayotganini tekshiradi; `<source>` va `<iframe src>` manzillarini topib ko'rsatadi.

### 4. Yakun va baholash (42–45 daqiqa)
- Uchala media turini joylagan o'quvchilarga **"Media ustasi"** yulduzchasini berish.
- 1–2 ta eng ijodiy variantni ekranda ko'rsatib maqtash.
