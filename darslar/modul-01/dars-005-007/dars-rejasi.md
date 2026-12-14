# 5, 6, 7-chi amaliy darslar — Apple Watch Series 3 sayt kloni

- **Modul:** 01-modul — HTML asoslari va Flexboxga kirish (1–22-darslar)
- **Turi:** 3 kunlik yagona amaliy loyiha darslari (yangi nazariya yo‘q — 4-darsdagi Display Flex ma’ruzasining amaliy davomi)
- **Davomiyligi:** 3 × 45 daqiqa (5-, 6- va 7-darslar)
- **Maqsad:** 4-darsda o‘rganilgan `display: flex`, `flex-direction`, `gap`, `justify-content` va `align-items` xususiyatlarini haqiqiy **Apple Watch Series 3** sayt klonini yaratish orqali mustahkamlash.
- **Kerakli vositalar:** VS Code, Live Server, brauzer (Chrome), [slayd.html](./slayd.html), [amaliyot/index.html](./amaliyot/index.html), [amaliyot/starter.html](./amaliyot/starter.html)

---

## 3 ta amaliy dars bo‘yicha taqsimot

### 5-amaliy dars (1-kun — 45 daqiqa): Header va "Freedom calls." Hero bo‘limi
- **0–5 daqiqa (Qizdirish):** 4-darsdan 3 ta tezkor savol (`display: flex` qayerga yoziladi, `justify-content: space-between` nima qiladi, `gap` ning vazifasi).
- **5–15 daqiqa ("Men yozaman" namoyishi):** O‘qituvchi [slayd.html](./slayd.html) (4-slayd Live Demo) va [amaliyot/index.html](./amaliyot/index.html) orqali tayyor Apple Watch saytini ko‘rsatadi.
  - *Hayotiy o‘xshatish:* Header — tarozining ikki pallasi: chapda Apple logotipi, o‘ngda menyu havolalari (`space-between`).
- **15–37 daqiqa (Amaliyot — [amaliyot/starter.html](./amaliyot/starter.html) 1-bosqich):**
  1. `.header-container` ga `display: flex; align-items: center; justify-content: space-between;` yozish.
  2. `.nav-list` ga `display: flex; align-items: center; gap: 32px;` qo‘shib menyu havolalarini bir qatorga qo‘yish.
- **37–45 daqiqa (Tekshiruv va yakun):** Brauzerda Header va Hero ("Freedom calls.") qismini asl rasm bilan solishtirish.

### 6-amaliy dars (2-kun — 45 daqiqa): 3 ustunli imkoniyatlar va Nike Sport Band promo
- **0–5 daqiqa (Takrorlash):** 5-darsdagi Header menyusi natijasini qisqa ko‘rib chiqish.
- **5–12 daqiqa ("Biz yozamiz"):** Slaydning 5-sahifasida 3 ustun qanday `flex` va `gap` bilan yonma-yon tizilishini ko‘rish.
- **12–37 daqiqa (Amaliyot — [amaliyot/starter.html](./amaliyot/starter.html) 2-bosqich):**
  1. `.features-list` ga `display: flex; gap: 72px;` va `.feature-item` ga `flex: 1;` yozib, 3 ta imkoniyat ustunini teng joylashtirish.
  2. `.promo-container` ga `display: flex; align-items: center; justify-content: space-between; gap: 60px;` yozib, chapda "Nike Sport Band." matnini, o‘ngda esa soat rasmini tekislash.
- **37–45 daqiqa (Juftlik tekshiruvi):** Do‘sti bilan 3 ustun tengligini va rasmning matn bilan markazlashganini tekshirish.

### 7-amaliy dars (3-kun — 45 daqiqa): "Take control of your health." banneri va yakuniy sayqallash
- **0–5 daqiqa (Takrorlash):** `justify-content: flex-end` nima vazifa bajarishini eslash (elementlarni o‘ng chetga suradi).
- **5–35 daqiqa (Amaliyot — [amaliyot/starter.html](./amaliyot/starter.html) 3-bosqich + Yulduzcha):**
  1. `.runners-container` ga `display: flex; justify-content: flex-end;` yozib, qora o‘rmon fonidagi oq matn va tugmani bannerning o‘ng tomoniga joylash.
  2. **"Yulduzcha" topshiriq:** `:root` ichidagi `--color-primary` rangini o‘zgartirib sinash, so‘ngra asl `#ea625c` korall-qizil rangi bilan solishtirish va brauzerni kichraytirib mobil ko‘rinishini tekshirish.
- **35–42 daqiqa (Juftlik tekshiruvi):** Saytning boshidan oxirigacha barcha 5 ta bo‘limini asl maket bilan solishtirish.
- **42–45 daqiqa (Yakun va baholash):** Loyihani to‘liq yig‘gan o‘quvchilarga **"Apple Watch Ustasi"** yulduzchasini berish. Keyingi 8-darsda (`:hover`, `opacity`, `transition`) tugmalarni jonlantirishni e’lon qilish.
