# Dars №004: Umumiy ma’ruza — Display Flex asoslari (yo‘nalish, tekislash va o‘rash)

- **Modul:** 01-modul — HTML asoslari va Flexboxga kirish (1–22-darslar)
- **Davomiyligi:** 45 daqiqa
- **Turi:** Yagona umumiy ma’ruza + qisqa amaliyot (keyingi 5, 6, 7-darslar — to‘liq amaliy mashg‘ulot)
- **Maqsad:** Flexboxning 6 ta asosiy xususiyatini (`display: flex`, `flex-direction`, `gap`, `justify-content`, `align-items`, `flex-wrap`) bitta ma’ruzada tushunish va amalda sinab ko‘rish.
- **Kerakli vositalar:** VS Code, Live Server, brauzer (Chrome), [slayd.html](./slayd.html), [amaliyot/index.html](./amaliyot/index.html), [amaliyot/starter.html](./amaliyot/starter.html)

---

## 45 daqiqalik dars rejasi

### 1. Qizdirish (0–5 daqiqa)
O‘tgan 3-dars ("Sarlavhalar va paragraflar: `h1–h6`, `p`") bo‘yicha 3 ta tezkor savol:
1. Sahifadagi eng katta bosh sarlavha qaysi teg bilan yoziladi? (`<h1>`)
2. Oddiy matn abzasini chiqarish uchun qaysi teg ishlatiladi? (`<p>`)
3. Bir nechta `<p>` yoki `<div>` yozsak, ular brauzerda yonma-yon chiqadimi yoki ustma-ust? (Ustma-ust! Bugun ularni boshqarish sirini o‘rganamiz.)

### 2. Nazariya (5–15 daqiqa — maksimum 10 daqiqa)
- **Hayotiy o‘xshatish:**
  - **Flex-konteyner** — bu **stol** (yoki poyezd relsi). Qoidani faqat **ota elementga** yozamiz!
  - **1-guruh (Yo‘nalish va masofa):** `display: flex;` stolni ishga tushiradi; `flex-direction` (`row` / `column`) qator yoki ustunni tanlaydi; `gap` orasiga bir xil bo‘shliq qo‘yadi.
  - **2-guruh (Tekislash va o‘rash):** `justify-content` asosiy o‘q (rels) bo‘ylab, `align-items` ko‘ndalang o‘q (tik chiziq) bo‘ylab tekislaydi; `flex-wrap: wrap` sig‘magan elementlarni keyingi qatorga tushiradi.
- **Jonli namoyish:** Slaydning 4- va 5-sahifalaridagi **Live Demo** orqali har bir CSS parametri qo‘shilganda sahifa qanday o‘zgarishini ketma-ket ko‘rsating.

### 3. Amaliyot (15–37 daqiqa — 22 daqiqa)
- **"Men yozaman" (5 daqiqa):** O‘qituvchi [amaliyot/index.html](./amaliyot/index.html) faylida Sinf menyusi (`row`), Kitob javoni (`column`) va Markaziy banner (`center`) namunalarini ko‘rsatadi.
- **"Biz yozamiz" (7 daqiqa):** `row` ni `column` ga, `justify-content: center` ni `space-between` ga almashtirib natijani oldindan taxmin qilamiz.
- **"Sen yozasan" (10 daqiqa):** O‘quvchilar [amaliyot/starter.html](./amaliyot/starter.html) faylida 1-daraja (**Sinf menyusi**) va 2-daraja (**Kitob javoni**) topshiriqlarini bajaradi.

### 4. Juftlik tekshiruvi (37–42 daqiqa)
- [ ] Menyu elementlari yonma-yon (`row`) va orasida `gap` bor.
- [ ] Kitob kartalari ustma-ust (`column`) joylashgan.
- [ ] Flexbox qoidalari ichki elementga emas, ota konteynerga yozilgan.

### 5. Yakun (42–45 daqiqa)
- **3 ta asosiy fikr:**
  1. `display: flex`, `flex-direction` va `gap` yo‘nalish hamda masofani boshqaradi.
  2. `justify-content` va `align-items` elementlarni tekislaydi (markazga yoki chetlarga).
  3. `flex-wrap: wrap` joy yetmaganda yangi qatorga o‘tkazadi.
- **Ixtiyoriy uyga vazifa:** [uyga-vazifa.md](./uyga-vazifa.md) bo‘yicha mini menyu va ro‘yxat yasash.
- **Keyingi 3 ta dars (5, 6, 7-darslar):** Yangi ma’ruza bo‘lmaydi — 3 ta ketma-ket **amaliy darsda** bu bilimlarning hammasini real loyihalarda mustahkamlaymiz!
