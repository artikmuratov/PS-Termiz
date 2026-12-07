# Kunlik Hisobot — Dars №015 (Qayta topshirildi)

- **Sana:** 2026-12-05 (birinchi topshirish: 2026-12-04)
- **Modul:** 01-modul — HTML asoslari
- **Mavzu:** Formalar 1 (`<form>`, `<input>`, `<label>`)

## Tayyorlangan materiallar
- [Dars rejasi (1-kun)](./dars-rejasi.md)
- [Mustahkamlash darsi rejasi (2-kun, 45 daqiqa amaliyot)](./amaliy-dars-rejasi.md)
- [Ma'ruza slaydi](./slayd.html)
- [Amaliy mini-dastur (namuna)](./amaliyot/index.html)
- [Amaliy starter shablon (3 darajali)](./amaliyot/starter.html)
- [Uyga vazifa](./uyga-vazifa.md)

## 11-amaliy dars tahlili va aniqlangan xatolar yechimi

1. **`amaliyot/starter.html` fayli yetishmasligi:**
   - *Muammo:* `dars-015/amaliyot/` papkasida faqat `index.html` mavjud edi; 2-kunlik 45 daqiqalik mustahkamlash darsi uchun «Misol → Sening varianting» tamoyilidagi 3 darajali `starter.html` shabloni yaratilmagan edi.
   - *Yechim:* [amaliyot/starter.html](./amaliyot/starter.html) fayli 3 darajali (Oson, O'rta, Yulduzcha) tayyor misollar va o'quvchi kod yozishi uchun ajratilgan bloklar bilan yaratildi.
2. **`amaliy-dars-rejasi.md` da starter shablonga bog'lanish yo'qligi:**
   - *Muammo:* Mustahkamlash darsi rejasida `starter.html` havolasi berilmagan va topshiriqlar shablonga bog'lanmagan edi.
   - *Yechim:* [amaliy-dars-rejasi.md](./amaliy-dars-rejasi.md) `amaliyot/starter.html` dagi 3 darajali topshiriqlarga moslab yangilandi.
3. **`slayd.html` dagi Live Demo va Amaliyot slaydida kamchiliklar:**
   - *Muammo:* 4-slayddagi (`demo1Lines`) `<input>` elementlarida `name="ism"` va `name="email"` atributlari tushib qolgan, 6-slaydda esa `amaliyot/starter.html` havolasi yo'q edi.
   - *Yechim:* [slayd.html](./slayd.html) da `demo1Lines` ga `name` atributlari qo'shildi hamda 6-slaydga `amaliyot/starter.html` havolasi kiritildi.
4. **Katalog fayllarida (`README.md` va `index.html`) havola yetishmovchiligi:**
   - *Muammo:* Loyiha ildizidagi jadval va kartochkada 15-dars uchun `starter.html` havolasi yo'q edi.
   - *Yechim:* [README.md](../../../README.md) va [index.html](../../../index.html) ga `starter.html` havolasi qo'shildi.

## Brauzerda tekshiruv (CUA MCP)
- `amaliyot/index.html` va `slayd.html?sahifa=4` CUA MCP (`cua-driver`) orqali izolyatsiyalangan Chromium oynasida ochilib, UIA daraxtida barcha `<label>` va `<input>` bog'lanishlari (`Ismingiz:`, `Email manzilingiz:`, `Parol:`, `Yoshingiz:`) hamda Live Demo elementlari tekshirildi.

## Git / GitHub holati
- **Branch:** `main`
- **Holat:** Tuzatishlar va yangilangan hisobot commit qilinmoqda (`origin` remote'ga push qilinadi).
