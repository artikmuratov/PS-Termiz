# Dars №007: 3-amaliy dars — O‘raladigan kartalar va hisob paneli

- **Modul:** 01-modul — HTML asoslari va Flexboxga kirish (1–22-darslar)
- **Turi:** To‘liq amaliy mustahkamlash darsi (yangi nazariya yo‘q — yakuniy Flexbox amaliyoti)
- **Davomiyligi:** 45 daqiqa
- **Maqsad:** 4-darsda o‘tilgan `justify-content`, `align-items`, `flex-wrap` va `gap` xususiyatlarini ikki xil real maket (*Klub a’zolari kartalari* va *O‘yin hisob paneli*) orqali mustahkamlash.
- **Kerakli vositalar:** VS Code, Live Server, brauzer (Chrome), [slayd.html](./slayd.html), [amaliyot/index.html](./amaliyot/index.html), [amaliyot/starter.html](./amaliyot/starter.html)

---

## 45 daqiqalik amaliy dars rejasi

### 1. Tezkor takrorlash va maqsad (0–5 daqiqa)
6-darsdagi 3 ta asosiy qoidani eslash:
1. `justify-content` elementlarni **asosiy o‘q** bo‘ylab joylaydi (`center`, `space-between`, `space-around`).
2. `align-items` elementlarni **ko‘ndalang o‘q** bo‘ylab tekislaydi (`center`).
3. `flex-wrap: wrap` sig‘magan kartalarni avtomatik keyingi qatorga tushiradi.

O‘qituvchi [amaliyot/index.html](./amaliyot/index.html) namunasini ko‘rsatib, bugungi **"Misol → Sening varianting"** 3 darajali mashqini tushuntiradi.

### 2. Mustaqil amaliyot: 3 darajali mashqlar (5–35 daqiqa — 30 daqiqa)
*(O‘quvchilar [amaliyot/starter.html](./amaliyot/starter.html) faylida yakka yoki juftlikda ishlaydi; o‘qituvchi zal bo‘ylab yurib yordam beradi.)*

- **1-daraja (Oson — 10 daqiqa): Klub a’zolari kartalari (`flex-wrap`)**
  - *Tayyor misol:* 4 ta a’zo kartasi tor joyda keyingi qatorga o‘tayotgan `.members-namuna` konteyneri.
  - *Sening varianting:* `.my-members` klassiga `display: flex; flex-wrap: wrap; justify-content: space-around; gap: 12px;` yozib, 6 ta klub a’zosining ismi va sevimli mashg‘ulotini kartochkalarga joylash.
- **2-daraja (O‘rta — 12 daqiqa): O‘yin hisob paneli (`space-between` + `align-items`)**
  - *Tayyor misol:* Jamoalar nomi, hisob va vaqt bitta panelda vertikal markazlashgan `.score-namuna` konteyneri.
  - *Sening varianting:* `.my-score` klassiga `display: flex; justify-content: space-between; align-items: center; gap: 12px;` yozib, o‘z sevimli o‘yin yoki futbol jamoalari hisob panelini yaratish.
- **3-daraja ("Yulduzcha" — 8 daqiqa, tez bitirganlar uchun): O‘yin g‘olibi kartochkasi**
  - *Tayyor misol:* Chap tomonda jamoa nomi va kubok markazda, o‘ng tomonda esa "Tabriklaymiz!" tugmasi turgan murakkab Flexbox paneli.
  - *Sening varianting:* `.my-winner` panelini `space-between` va `align-items: center` bilan tekislab, ichidagi `.my-winner-badge` ni `justify-content: center; align-items: center;` bilan markazlash!

### 3. Juftlik tekshiruvi (35–42 daqiqa)
O‘quvchilar yonidagi do‘stining `starter.html` natijasini brauzerda tekshiradi:
- [ ] Klub kartalari brauzer oynasi torayganda keyingi qatorga o‘tadi (`flex-wrap: wrap`).
- [ ] Hisob panelining 3 ta qismi (chap, o‘rta, o‘ng) bir qatorda va vertikal markazda turibdi.
- [ ] Barcha konteynerlarda `gap` ishlatilgan.

### 4. Yakun va baholash (42–45 daqiqa)
- Barcha darajalarni bajargan o‘quvchilarga **"Flexbox chempioni"** yulduzchasini berish.
- 1–2 ta eng chiroyli hisob panelini ekranda ko‘rsatib maqtash.
- **Keyingi darsda (8-dars):** Matnni belgilash teglari (`<strong>`, `<em>`, `<br>`, `<hr>`) bilan qisqa maqola formatlashni o‘rganamiz!
