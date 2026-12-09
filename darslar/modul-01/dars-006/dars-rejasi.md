# Dars №006: Ma’ruza — Flexbox tekislash va o‘rash (`justify-content`, `align-items`, `flex-wrap`)

- **Modul:** 01-modul — HTML asoslari va Flexboxga kirish (1–22-darslar)
- **Davomiyligi:** 45 daqiqa
- **Turi:** Ma’ruza + qisqa amaliyot
- **Maqsad:** Asosiy va ko‘ndalang o‘qni farqlash; `justify-content`, `align-items` va `flex-wrap` yordamida elementlarni markazlash hamda yangi qatorga o‘tkazish.
- **Kerakli vositalar:** VS Code, Live Server, brauzer (Chrome), [slayd.html](./slayd.html), [amaliyot/index.html](./amaliyot/index.html), [amaliyot/starter.html](./amaliyot/starter.html)

---

## 45 daqiqalik dars rejasi

### 1. Qizdirish (0–5 daqiqa)
O‘tgan 4–5-darslar bo‘yicha 3 ta tezkor savol:
1. `flex-direction: row` va `column` qanday farq qiladi? (`row` — qator, `column` — ustun)
2. Elementlar orasidagi bo‘shliqni qaysi xususiyat beradi? (`gap`)
3. `display: flex` qaysi elementga yoziladi? (Ota konteynerga)

### 2. Nazariya (5–15 daqiqa — maksimum 10 daqiqa)
- **Hayotiy o‘xshatish:**
  - **Asosiy o‘q** — bu **poyezd relsi** (elementlar tizilgan yo‘nalish). `justify-content` elementlarni shu rels bo‘ylab siljitadi (`center`, `space-between`, `space-around`).
  - **Ko‘ndalang o‘q** — relsga **tik chiziq**. `align-items` elementlarni shu chiziq bo‘ylab tekislaydi (`center`, `flex-start`, `flex-end`).
  - **`flex-wrap: wrap`** — xuddi daftarga yozayotganda qator to‘lsa, keyingi qatorga tushganingizdek, ekran toraysa elementlarni keyingi qatorga o‘tkazadi.
- **Jonli namoyish:** Slaydning 4- va 5-sahifalaridagi **Live Demo** orqali **Markazdagi salomlashuv kartasi** va **Mavzu yorliqlari** kodining jonli natijasini ko‘rsating.

### 3. Amaliyot (15–37 daqiqa — 22 daqiqa)
- **"Men yozaman" (5 daqiqa):** O‘qituvchi [amaliyot/index.html](./amaliyot/index.html) faylida `justify-content: center; align-items: center;` qanday qilib matnni quti o‘rtasiga qo‘yishini va `flex-wrap: wrap` qanday qilib yorliqlarni keyingi qatorga tushirishini ko‘rsatadi.
- **"Biz yozamiz" (7 daqiqa):** `justify-content: center` ni `space-between` ga almashtirib, o‘zgarishni birgalikda kuzatamiz.
- **"Sen yozasan" (10 daqiqa):** O‘quvchilar [amaliyot/starter.html](./amaliyot/starter.html) faylida 1-daraja (**Markazdagi salomlashuv kartasi**) va 2-daraja (**Mavzu yorliqlari**) topshiriqlarini bajaradi.

### 4. Juftlik tekshiruvi (37–42 daqiqa)
O‘quvchilar yonidagi do‘stining sahifasini brauzerda ochib, tekshiradi:
- [ ] Salomlashuv kartasidagi matn va tugma qutining qoq o‘rtasida turibdi.
- [ ] Mavzu yorliqlari tor joyda keyingi qatorga chiroyli tushyapti (`flex-wrap: wrap`).
- [ ] O‘quvchi asosiy o‘q (`justify-content`) va ko‘ndalang o‘q (`align-items`) farqini aytib bera oladi.

### 5. Yakun (42–45 daqiqa)
- **3 ta asosiy fikr:**
  1. `justify-content` elementlarni **asosiy o‘q** bo‘ylab joylaydi (`center`, `space-between`).
  2. `align-items` elementlarni **ko‘ndalang o‘q** bo‘ylab tekislaydi (`center`).
  3. `flex-wrap: wrap` elementlar sig‘maganda keyingi qatorga o‘tkazadi.
- **Ixtiyoriy uyga vazifa:** [uyga-vazifa.md](./uyga-vazifa.md) bo‘yicha markaziy banner va sevimli o‘yin yorliqlarini yasash.
- **Keyingi darsda (7-dars):** To‘liq 45 daqiqalik **amaliy mustahkamlash** darsida *Klub a’zolari kartalari* (`flex-wrap`) va *O‘yin hisob paneli* (`space-between`, `align-items: center`) ni yasaymiz!
