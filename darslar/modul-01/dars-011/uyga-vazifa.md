# Uyga Vazifa — Dars №011: Formalar 1 (`<form>`, `<input>`, `<label>`)

- **Modul:** 01-modul — HTML asoslari
- **Taxminiy vaqt:** 15–20 daqiqa
- **Maqsad:** `<form>`, `<label>` va `<input>` yordamida mustaqil ro'yxatdan o'tish formasi yaratish.

---

## Topshiriq sharti
O'zingiz yoqtirgan to'garak (masalan, **Shaxmat klubi**, **Robototexnika** yoki **Dasturchilar jamoasi**) uchun ro'yxatdan o'tish formasini yasang.

### Bajarish qadamlari
1. Yangi `forma.html` fayli oching va asosiy HTML tuzilmasini yozing.
2. `<h1>` bilan klub nomini yozing va `<form action="https://echo.htmlacademy.ru" method="POST">` tegini oching.
3. Kamida 3 ta maydon qo'shing: **Ism** (`text`), **Email** (`email`) va **Parol** (`password`).
4. Har bir `<input>` uchun `for`/`id` orqali bog'langan `<label>`, `name` atributi, `placeholder` va majburiy maydonlarga `required` yozing.
5. Eng pastiga `<input type="submit" value="A'zo bo'lish">` tugmasini qo'shing.

### "Yulduzcha" qo'shimcha topshiriq (ixtiyoriy)
- Formaga **Yosh** (`type="number"`, `min="7"`, `max="18"`) va **Sevimli rang** (`type="color"`) maydonlarini ham qo'shib ko'ring.

---

## O'zingni tekshir (Cheklist)
- [ ] Fayl brauzerda xatosiz ochilyaptimi?
- [ ] Har bir `<label>` bosilganda tegishli `<input>` katagi tanlanyaptimi?
- [ ] Parol maydoniga yozganda harflar nuqtacha bo'lib yashirinyaptimi?
- [ ] Tugmani bosganda ma'lumotlar `echo.htmlacademy.ru` sahifasida ko'rinyaptimi?
