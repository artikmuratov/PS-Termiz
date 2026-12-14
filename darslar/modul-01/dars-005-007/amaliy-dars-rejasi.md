# Amaliy Topshiriqlar Rejasi — 5, 6, 7-chi amaliy darslar (Apple Watch sayt kloni)

- **Modul:** 01-modul — HTML asoslari va Flexboxga kirish
- **Turi:** Yagona ko‘p bosqichli amaliy loyiha (5-, 6-, 7-amaliy darslar)
- **Asosiy fayl:** [amaliyot/starter.html](./amaliyot/starter.html)
- **Tayyor namuna:** [amaliyot/index.html](./amaliyot/index.html) | [amaliyot/css/styles.css](./amaliyot/css/styles.css)

---

## Bosqichma-bosqich amaliy topshiriqlar

### 1-bosqich (5-amaliy dars — Oson): Header va Menyu qatori
1. `amaliyot/starter.html` faylini VS Code va Live Server da oching.
2. `/* 5-AMALIY DARS */` izohini toping.
3. `.header-container` ichiga yozing:
   ```css
   display: flex;
   align-items: center;
   justify-content: space-between;
   ```
4. `.nav-list` ichiga yozing:
   ```css
   display: flex;
   align-items: center;
   gap: 32px;
   ```
5. **Kutilgan natija:** Apple logotipi chapda, 4 ta menyu havolasi o‘ngda bir tekis qatorda turadi.

### 2-bosqich (6-amaliy dars — O‘rta): 3 ustun va Nike Sport Band promo
1. `/* 6-AMALIY DARS */` izohini toping.
2. `.features-list` va `.feature-item` ichiga yozing:
   ```css
   .features-list {
     display: flex;
     gap: 72px;
   }
   .feature-item {
     flex: 1;
   }
   ```
3. `.promo-container` ichiga yozing:
   ```css
   display: flex;
   align-items: center;
   justify-content: space-between;
   gap: 60px;
   ```
4. **Kutilgan natija:** 3 ta imkoniyat ustuni teng kenglikda yonma-yon chiqadi; Nike Sport Band matni va rasmi markaziy chiziq bo‘yicha tekislanadi.

### 3-bosqich (7-amaliy dars — Yulduzcha): Health banneri va shaxsiy aksent
1. `/* 7-AMALIY DARS */` izohini toping.
2. `.runners-container` ichiga yozing:
   ```css
   display: flex;
   justify-content: flex-end;
   ```
3. **Yulduzcha (ixtiyoriy):**
   - Yuqoridagi `:root` blokida `--color-primary` rangini bir marta o‘zingiz yoqtirgan sport rangiga almashtirib ko‘ring (masalan `#f97316` yoki `#10b981`), natijani ko‘rgach yana `#ea625c` asl rangiga qaytaring.
   - Brauzer oynasini toraytirib (`768px` dan kichik), mobil ko‘rinishda bo‘limlar ustma-ust chiroyli tushishini tekshiring.

---

## Yakuniy tekshiruv cheklisti
- [ ] Header logotipi va menyusi bir qatorda (`space-between`).
- [ ] Hero bo‘limida soat rasmi o‘ng chekkaga to‘g‘ri joylashgan.
- [ ] 3 ta imkoniyat ustuni yonma-yon (`flex: 1`, `gap: 72px`).
- [ ] Nike Sport Band matni va rasmi vertikal markazlashgan.
- [ ] Pastki Health banneri matni o‘ng tomonda (`justify-content: flex-end`).
