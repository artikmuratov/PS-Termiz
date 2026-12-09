# Dars №004: Ma’ruza — Display Flex asoslari (`display: flex`, `flex-direction`, `gap`)

- **Modul:** 01-modul — HTML asoslari va Flexboxga kirish (1–22-darslar)
- **Davomiyligi:** 45 daqiqa
- **Turi:** Ma’ruza + qisqa amaliyot
- **Maqsad:** `display: flex`, `flex-direction` (`row` / `column`) va `gap` yordamida elementlarni qator yoki ustun ko‘rinishida joylashtirishni o‘rganish.
- **Kerakli vositalar:** VS Code, Live Server, brauzer (Chrome), [slayd.html](./slayd.html), [amaliyot/index.html](./amaliyot/index.html), [amaliyot/starter.html](./amaliyot/starter.html)

---

## 45 daqiqalik dars rejasi

### 1. Qizdirish (0–5 daqiqa)
O‘tgan 3-dars ("Sarlavhalar va paragraflar: `h1–h6`, `p`") bo‘yicha 3 ta tezkor savol:
1. Sahifadagi eng katta bosh sarlavha qaysi teg bilan yoziladi? (`<h1>`)
2. Oddiy matn abzasini chiqarish uchun qaysi teg ishlatiladi? (`<p>`)
3. Bir nechta `<p>` yoki `<div>` yozsak, ular brauzerda qanday joylashadi — yonma-yonmi yoki ustma-ust? (Ustma-ust! Bugun ularni yonma-yon qilish sirini o‘rganamiz.)

### 2. Nazariya (5–15 daqiqa — maksimum 10 daqiqa)
- **Hayotiy o‘xshatish:**
  - **Flex-konteyner** — bu **stol** (yoki javon).
  - **Flex-elementlar** — stol ustiga qo‘yilgan **buyumlar** (kitob, qalam, daftar).
  - Qoidani har bir buyumga alohida emas, **faqat stolga (ota elementga)** yozamiz!
- **3 ta asosiy CSS xususiyati:**
  1. `display: flex;` — ota elementni flex-konteynerga aylantiradi; ichidagi elementlar darhol yonma-yon tiziladi.
  2. `flex-direction: row;` — elementlarni **qator** (gorizontal) bo‘ylab joylaydi (standart holat).
     `flex-direction: column;` — elementlarni **ustun** (vertikal) bo‘ylab joylaydi.
  3. `gap: 12px;` — elementlar orasida bir xil bo‘shliq (masofa) qoldiradi.
- **Jonli namoyish:** Slaydning 4- va 5-sahifalaridagi **Live Demo** orqali `.menu` (`row`) va `.books` (`column`) kodlari qatorma-qator yozilishi bilan o‘ng tomondagi natija qanday o‘zgarishini ko‘rsating.

### 3. Amaliyot (15–37 daqiqa — 22 daqiqa)
- **"Men yozaman" (5 daqiqa):** O‘qituvchi [amaliyot/index.html](./amaliyot/index.html) faylini brauzerda ochib, **Sinf menyusi** (`row`) va **Kitob javoni** (`column`) qanday ishlashini ko‘rsatadi.
- **"Biz yozamiz" (7 daqiqa):** O‘quvchilar bilan birgalikda `flex-direction: row` ni `column` ga almashtirib, `gap` qiymatini `12px` dan `24px` ga o‘zgartirib natijani oldindan taxmin qilamiz.
- **"Sen yozasan" (10 daqiqa):** Har bir o‘quvchi [amaliyot/starter.html](./amaliyot/starter.html) faylini ochib, 1-daraja (**Sinf menyusi**) va 2-daraja (**Kitob javoni**) topshiriqlarida o‘z variantini yozadi:
  1. **Sinf menyusi:** `display: flex; flex-direction: row; gap: 12px;` yozib, 4 ta sevimli fanni gorizontal menyuga joylashtiradi.
  2. **Kitob javoni:** `display: flex; flex-direction: column; gap: 10px;` yozib, 3 ta kitob kartasini ustun qilib teradi.

### 4. Juftlik tekshiruvi (37–42 daqiqa)
O‘quvchilar yonidagi do‘stining sahifasini brauzerda ochib, quyidagilarni tekshiradi:
- [ ] Menyu elementlari yonma-yon (`row`) joylashgan va orasida `gap` bor.
- [ ] Kitob kartalari ustma-ust (`column`) joylashgan.
- [ ] Flexbox qoidalari ichki elementga emas, aynan **ota konteynerga** yozilgan.

### 5. Yakun (42–45 daqiqa)
- **3 ta asosiy fikr:**
  1. `display: flex` ota elementga yoziladi va uning bolalarini boshqaradi.
  2. `flex-direction` yo‘nalishni tanlaydi: `row` (qator) yoki `column` (ustun).
  3. `gap` elementlar orasidagi bo‘shliqni bir xil va chiroyli saqlaydi.
- **Ixtiyoriy uyga vazifa:** [uyga-vazifa.md](./uyga-vazifa.md) bo‘yicha o‘zining sevimli o‘yin menyusi va filmlar ro‘yxatini yasash.
- **Keyingi darsda (5-dars):** Yangi nazariya bo‘lmaydi — to‘liq 45 daqiqalik **amaliy mustahkamlash** darsida *Haftalik mashg‘ulotlar tasmasi* va *Sayohat marshruti* maketlarini tuzamiz!
