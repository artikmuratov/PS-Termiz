# Mustahkamlash Darsi (45 daqiqalik to‘liq amaliyot) — Dars №004: Display Flex asoslari

- **Modul:** 01-modul — HTML asoslari va Flexboxga kirish
- **Turi:** To‘liq amaliy mustahkamlash darsi (yangi nazariya yo‘q)
- **Davomiyligi:** 45 daqiqa
- **Maqsad:** `display: flex`, `flex-direction` (`row` / `column`) va `gap` xususiyatlarini 3 darajali amaliy topshiriqlar orqali mustahkamlash.
- **Kerakli fayllar:** [amaliyot/index.html](./amaliyot/index.html), [amaliyot/starter.html](./amaliyot/starter.html), [slayd.html](./slayd.html)

---

## 45 daqiqalik amaliy reja

### 1. Tezkor takrorlash va maqsad (0–5 daqiqa)
- 4-darsdagi 3 ta asosiy fikrni og‘zaki eslash:
  1. `display: flex` qaysi elementga yoziladi? (Ota konteynerga)
  2. `row` va `column` nimani o‘zgartiradi? (Qator va ustun yo‘nalishini)
  3. Elementlar orasini ochish uchun qaysi xususiyat ishlatiladi? (`gap`)
- O‘quvchilarga [amaliyot/starter.html](./amaliyot/starter.html) faylini ochtirish va **"Misol → Sening varianting"** 3 darajali topshirig‘ini tushuntirish.

### 2. Mustaqil amaliyot: 3 darajali topshiriq (5–35 daqiqa — 30 daqiqa)
*(O‘quvchilar `amaliyot/starter.html` faylida yakka yoki juftlikda ishlaydi; o‘qituvchi zal bo‘ylab yurib yordam beradi.)*

- **1-daraja (Oson — 10 daqiqa): Sinf menyusi (`row`)**
  - *Tayyor misol:* 3 ta fan havolasi yonma-yon turgan `.menu-namuna` konteyneri.
  - *Sening varianting:* `.my-menu` klassiga `display: flex; flex-direction: row; gap: 14px;` yozib, HTML qismida o‘zing yoqtirgan 4 ta fan yoki bo‘lim havolasini (`<a>`) yaratish.
- **2-daraja (O‘rta — 12 daqiqa): Kitob javoni (`column`)**
  - *Tayyor misol:* 2 ta kitob kartasi ustma-ust joylashgan `.books-namuna` konteyneri.
  - *Sening varianting:* `.my-books` klassiga `display: flex; flex-direction: column; gap: 12px;` yozib, 3 ta sevimli kitob yoki o‘yin kartasini (`<article>`) nom va qisqa izoh bilan yasash.
- **3-daraja ("Yulduzcha" — 8 daqiqa, tez bitirganlar uchun): Mini profil paneli**
  - *Tayyor misol:* Chapda avatar belgisi, o‘ngda esa ism va qiziqishlari ustun bo‘lib turgan ichma-ich Flexbox (`.profile-namuna`).
  - *Sening varianting:* `.my-profile` konteynerini `row`, uning ichidagi `.my-profile-info` qismini esa `column` qilib, o‘z qahramoning vizitkasini tuzish!

### 3. Juftlik tekshiruvi (35–42 daqiqa)
- O‘quvchilar yonidagi do‘stining `starter.html` natijasini brauzerda tekshiradi:
  - [ ] 1-darajadagi menyu gorizontal (`row`) turibdi.
  - [ ] 2-darajadagi kartalar vertikal (`column`) terilgan.
  - [ ] Hamma bo‘limlarda `gap` orqali teng masofa berilgan.

### 4. Yakun va baholash (42–45 daqiqa)
- 3 ta darajani ham to‘liq bajarganlarga **"Flexbox ustasi"** yulduzchasini berish.
- 1–2 ta eng chiroyli ishni ekranda ko‘rsatib maqtash.
