# Dars №009: Amaliy dars — Interaktiv tugmalar va o‘yin kartalari (`:hover`, `opacity`, `transition`)

- **Modul:** 01-modul — HTML asoslari, Flexbox va CSS effektlar (1–22-darslar)
- **Turi:** To‘liq amaliy mustahkamlash darsi (yangi nazariya yo‘q — 8-dars ma’ruzasi davomi)
- **Davomiyligi:** 45 daqiqa
- **Maqsad:** 8-darsda o‘tilgan `:hover`, `opacity` va `transition` xususiyatlarini Flexbox bilan birga qo‘llab, interaktiv menyu va o‘yin kartalarini yasash.
- **Kerakli vositalar:** VS Code, Live Server, brauzer (Chrome), [slayd.html](./slayd.html), [amaliyot/index.html](./amaliyot/index.html), [amaliyot/starter.html](./amaliyot/starter.html)

---

## 45 daqiqalik amaliy dars rejasi

### 1. Tezkor takrorlash va maqsad (0–5 daqiqa)
8-darsdagi 3 ta asosiy qoidani eslash:
1. `:hover` — sichqoncha ustiga borganda ishga tushadigan holat.
2. `opacity` — `0` dan `1` gacha shaffoflik darajasi.
3. `transition: 0.3s;` — o‘zgarishni silliq qiladi (oddiy holatga yoziladi).

O‘qituvchi [amaliyot/index.html](./amaliyot/index.html) namunasini ko‘rsatib, bugungi **"Misol → Sening varianting"** 3 darajali mashqini tushuntiradi.

### 2. Mustaqil amaliyot: 3 darajali mashqlar (5–35 daqiqa — 30 daqiqa)
*(O‘quvchilar [amaliyot/starter.html](./amaliyot/starter.html) faylida yakka yoki juftlikda ishlaydi; o‘qituvchi zal bo‘ylab yurib yordam beradi.)*

- **1-daraja (Oson — 10 daqiqa): Harakatli menyu**
  - *Sening varianting:* `.my-nav a` havolalariga `transition: 0.3s;` berib, `:hover` da fon rangi va `transform: translateY(-3px);` qo‘shish.
- **2-daraja (O‘rta — 12 daqiqa): Sirli o‘yin kartalari (`opacity` + `:hover`)**
  - *Sening varianting:* `.my-game-card` kartalariga `opacity: 0.55; transition: 0.35s;` berish; `:hover` da esa `opacity: 1;` va `transform: scale(1.04);` yozish.
- **3-daraja ("Yulduzcha" — 8 daqiqa, tez bitirganlar uchun): Qahramonlar galereyasi**
  - *Sening varianting:* Flexbox (`display: flex; flex-wrap: wrap; gap: 12px;`) va `:hover` effektlarini birlashtirib, o‘z sevimli 4 ta qahramon kartasini yasash.

### 3. Juftlik tekshiruvi (35–42 daqiqa)
O‘quvchilar yonidagi do‘stining `starter.html` natijasini brauzerda tekshiradi:
- [ ] Menyu tugmalari ustiga borganda silliq rang o‘zgartiryapti (`transition`).
- [ ] O‘yin kartalari odatda yarim shaffof, `:hover` da to‘liq aniq (`opacity: 1`).
- [ ] Effektlar sakrab emas, yumshoq ishlayapti.

### 4. Yakun va baholash (42–45 daqiqa)
- Barcha darajalarni bajargan o‘quvchilarga **"Animatsiya ustasi"** yulduzchasini berish.
- **Keyingi darsda:** 10-dars — Havolalar (`<a>`, `href`, `target`) mavzusiga o‘tamiz!
