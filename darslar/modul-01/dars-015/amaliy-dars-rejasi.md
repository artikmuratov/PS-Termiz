# Mustahkamlash Darsi (45 daqiqalik to'liq amaliyot) — Dars №015: Formalar 1 (`<form>`, `<input>`, `<label>`)

- **Modul:** 01-modul — HTML asoslari
- **Turi:** To'liq amaliy mustahkamlash darsi (yangi nazariya yo'q)
- **Davomiyligi:** 45 daqiqa
- **Maqsad:** `<form>`, `<label>`, `<input>` (`text`, `email`, `password`, `number`, `submit`), `placeholder` va `required` ni amaliy mashqlar orqali mustahkamlash.
- **Kerakli fayllar:** [amaliyot/index.html](./amaliyot/index.html), [amaliyot/starter.html](./amaliyot/starter.html), [slayd.html](./slayd.html)

---

## 45 daqiqalik amaliy reja

### 1. Tezkor takrorlash va maqsad (0–5 daqiqa)
- O'tgan darsdagi 3 ta asosiy fikrni eslash:
  1. `<form>` barcha forma elementlarini o'rab turadi.
  2. `<label for="...">` va `<input id="...">` bir-biriga bog'lanadi.
  3. `type="password"` kiritilgan belgilarni yashiradi.
- O'qituvchi [amaliyot/index.html](./amaliyot/index.html) namunasini ko'rsatib, o'quvchilarga [amaliyot/starter.html](./amaliyot/starter.html) faylidagi **"Misol → Sening varianting"** 3 darajali topshirig'ini bajarishni tushuntiradi.

### 2. Mustaqil amaliyot: 3 darajali topshiriq (5–35 daqiqa — 30 daqiqa)
*(O'quvchilar `amaliyot/starter.html` ichida yakka yoki juftlikda ishlaydi; o'qituvchi zal bo'ylab yordam beradi.)*

- **1-daraja (Oson — 10 daqiqa):**
  - `starter.html` dagi 1-daraja namunasiga qarab, `<form action="https://echo.htmlacademy.ru" method="POST">` ichida **Ism** (`name="ism"`, `type="text"`) va **Parol** (`name="parol"`, `type="password"`) maydonlarini `<label>` bilan bog'lab yasash.
- **2-daraja (O'rta — 12 daqiqa):**
  - **Email** (`type="email"`) va **Yosh** (`type="number"`) maydonlarini qo'shish; barcha kataklarga `placeholder` yozish va muhim maydonlarga `required` qo'yish.
- **3-daraja ("Yulduzcha" — 8 daqiqa, tez bitirganlar uchun):**
  - Formaga **Tug'ilgan sana** (`type="date"`) yoki **Sevimli rang** (`type="color"`) maydonini hamda chiroyli `<input type="submit" value="Ro'yxatdan o'tish">` tugmasini qo'shish.

### 3. Juftlik tekshiruvi (35–42 daqiqa)
- O'quvchilar yonidagi do'stining formasini brauzerda sinab ko'radi: bo'sh qoldirilganda `required` ogohlantirish chiqaryaptimi, har bir `<label>` to'g'ri katakni faollashtiryaptimi?

### 4. Yakun va baholash (42–45 daqiqa)
- Barcha maydonlarni to'g'ri bog'lagan o'quvchilarga **"Forma ustasi"** yulduzchasini berish.
- 1–2 ta eng chiroyli ro'yxatdan o'tish formasini ekranda ko'rsatib maqtash.
