# Dars №008: Ma’ruza — `:hover`, `opacity` va `transition` asoslari

- **Modul:** 01-modul — HTML asoslari, Flexbox va CSS effektlar (1–22-darslar)
- **Davomiyligi:** 45 daqiqa
- **Turi:** Ma’ruza + qisqa amaliyot (keyingi 9-dars — to‘liq amaliy mustahkamlash)
- **Maqsad:** `:hover` holati, `opacity` shaffoflik xususiyati va `transition` silliq o‘tish effektini tushunish hamda tugma va kartalarda qo‘llash.
- **Kerakli vositalar:** VS Code, Live Server, brauzer (Chrome), [slayd.html](./slayd.html), [amaliyot/index.html](./amaliyot/index.html), [amaliyot/starter.html](./amaliyot/starter.html)

---

## 45 daqiqalik dars rejasi

### 1. Qizdirish (0–5 daqiqa)
O‘tgan 4–7-darslar (Flexbox) bo‘yicha 3 ta tezkor savol:
1. Elementlarni yonma-yon (`row`) yoki ustma-ust (`column`) joylash uchun ota konteynerga qaysi qoida yoziladi? (`display: flex;`)
2. Elementlar orasida bir xil bo‘shliq ochish uchun qaysi xususiyat ishlatiladi? (`gap`)
3. Elementni qutining naq o‘rtasiga keltirish uchun qaysi ikkita qoida birga yoziladi? (`justify-content: center; align-items: center;`)

### 2. Nazariya (5–15 daqiqa — maksimum 10 daqiqa)
- **Hayotiy o‘xshatishlar:**
  1. **`:hover` (Sehrli sichqoncha):** Sichqoncha kursorini tugma yoki karta ustiga olib borganda, element “uyg‘onib” rangini, soyasini yoki hajmini o‘zgartiradi (`.tugma:hover { ... }`).
  2. **`opacity` (Shaffoflik pardasi):** `1` — to‘liq aniq ko‘rinadi (100%), `0.5` — yarim shaffof (tuman ichida), `0` — mutlaqo ko‘rinmas.
  3. **`transition` (Silliq harakat):** Agar `transition: 0.3s;` yozmasak, rang birdan sakrab o‘zgaradi. `transition` esa o‘zgarishni yumshoq va silliq (multfilm kabi) qiladi!
- **Jonli namoyish:** Slaydning 4- va 5-sahifalaridagi **Live Demo** orqali `:hover`, `opacity` va `transition` qanday ishlashini ketma-ket ko‘rsating.

### 3. Amaliyot (15–37 daqiqa — 22 daqiqa)
- **"Men yozaman" (5 daqiqa):** O‘qituvchi [amaliyot/index.html](./amaliyot/index.html) faylida **Sehrli tugma** (`:hover` + `transition`) va **Shaffof karta** (`opacity: 0.6` -> `:hover` da `1`) namunalarini ko‘rsatadi.
- **"Biz yozamiz" (7 daqiqa):** `transition: 0.3s` ni `1.5s` ga, `opacity: 0.6` ni `0.2` ga o‘zgartirib, farqni birga kuzatamiz.
- **"Sen yozasan" (10 daqiqa):** O‘quvchilar [amaliyot/starter.html](./amaliyot/starter.html) faylida 1-daraja (**Sehrli tugma**) va 2-daraja (**Shaffof karta**) topshiriqlarini bajaradi.

### 4. Juftlik tekshiruvi (37–42 daqiqa)
- [ ] Sichqoncha tugma ustiga borganda (`:hover`) rangi silliq o‘zgarayapti.
- [ ] `transition` tugmaning oddiy holatiga yozilgan (faqat `:hover` ga emas).
- [ ] Shaffof karta ustiga borganda `opacity: 1` bo‘lib aniq ko‘rinmoqda.

### 5. Yakun (42–45 daqiqa)
- **3 ta asosiy fikr:**
  1. `:hover` — sichqoncha ustiga borganda ishlaydigan maxsus holat.
  2. `opacity` — `0` dan `1` gacha shaffoflikni boshqaradi.
  3. `transition: 0.3s;` — barcha o‘zgarishlarni silliq va chiroyli qiladi.
- **Ixtiyoriy uyga vazifa:** [uyga-vazifa.md](./uyga-vazifa.md) bo‘yicha 3 ta tugmali mini-panel yasash.
- **Keyingi dars (9-dars — Amaliy dars):** Yangi nazariya bo‘lmaydi — 45 daqiqa davomida `:hover`, `opacity` va `transition` bilan interaktiv o‘yin kartalari va harakatli menyu yasaymiz!
