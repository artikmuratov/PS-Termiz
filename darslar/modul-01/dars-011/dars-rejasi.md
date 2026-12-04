# Dars №011: Formalar 1 (`<form>`, `<input>`, `<label>`)

- **Modul:** 01-modul — HTML asoslari (1–18-darslar)
- **Davomiyligi:** 45 daqiqa
- **Maqsad:** `<form>`, `<label>` va `<input>` (`type="text"`, `email`, `password`, `number`, `submit`) teglari yordamida oddiy ro'yxatdan o'tish formasini yaratishni o'rganish.
- **Kerakli vositalar:** VS Code, Live Server, brauzer, [slayd.html](./slayd.html), [amaliyot/index.html](./amaliyot/index.html)

---

## 45 daqiqalik dars rejasi

### 1. Qizdirish (0–5 daqiqa)
O'tgan 10-dars ("Audio va video") bo'yicha 3 ta tezkor savol:
1. Saytga ovoz va video qo'shish uchun qaysi teglar ishlatiladi? (`<audio>` va `<video>`)
2. Pleyerning Play / Pause tugmalarini qaysi atribut chiqaradi? (`controls`)
3. Video boshlanishidan oldin ko'rinadigan muqova rasmi qaysi atribut bilan qo'yiladi? (`poster`)

### 2. Nazariya (5–15 daqiqa — maksimum 10 daqiqa)
- **Hayotiy o'xshatish:**
  - `<form>` — bu **anketa papkasi**: barcha savol va javob kataklarini bitta joyga jamlaydi.
  - `<label>` — bu **katakning yorlig'i** (masalan: *"Ismingiz:"*, *"Parol:"*).
  - `<input>` — bu foydalanuvchi **yozadigan bo'sh katak** (va `<input type="submit">` — jo'natish tugmasi).
- **Muhim bog'lanish (`for`, `id` va `name`):** `<label for="ism">` va `<input id="ism">` bir xil nomlansa, yorliq ustiga bosganda ham kursor avtomatik katak ichiga tushadi. `name="ism"` esa ma'lumot backendga qaysi nom bilan borishini belgilaydi.
- **Backendga ulash (`action` va `method`):** `<form action="https://echo.htmlacademy.ru" method="POST">` yozilganda, foydalanuvchi tugmani bosishi bilan barcha ma'lumotlar test serveriga yuboriladi va qanday ko'rinishda borgani ekranda ko'rinadi.
- **Asosiy `type` turlari va `required`:** `text` (oddiy matn), `email` (elektron pochta), `password` (yashirin parol nuqtachalari), `number` (raqam), `submit` (yuborish tugmasi). `placeholder` katak ichida ko'rinadigan yordamchi yozuv beradi; **`required`** esa maydonni majburiy qiladi — foydalanuvchi uni bo'sh qoldirib yuborishni bossa, brauzerning o'zi ogohlantirish chiqaradi.
- **Jonli namoyish:** Slaydning 4- va 5-sahifalaridagi **Live Demo** orqali kod qatorma-qator yozilishi va o'ng tomonda haqiqiy inputlar hamda yuborish tugmasi paydo bo'lishini ko'rsating.

### 3. Amaliyot (15–37 daqiqa — 22 daqiqa)
- **"Men yozaman" (5 daqiqa):** O'qituvchi [amaliyot/index.html](./amaliyot/index.html) faylini Live Server'da ochib, ism, email, parol va yosh maydonlarini to'ldirib ko'rsatadi.
- **"Biz yozamiz" (7 daqiqa):** O'quvchilar bilan birgalikda yangi `<label>` + `<input>` juftligi (masalan, *"Sevimli faningiz"*) qo'shiladi va `placeholder` o'zgartiriladi.
- **"Sen yozasan" (10 daqiqa):** Har bir o'quvchi o'z HTML faylida **"Ro'yxatdan o'tish formasi"** yasaydi:
  1. `<form action="https://echo.htmlacademy.ru" method="POST">` ochib, kamida 3 ta maydon (*Ism*, *Email*, *Parol*) qo'shadi.
  2. Har bir `<input>` uchun `for`/`id` bilan bog'langan `<label>` hamda `name` atributini yozadi.
  3. Oxiriga `<input type="submit" value="Yuborish">` tugmasini qo'shadi.

### 4. Juftlik tekshiruvi (37–42 daqiqa)
- O'quvchilar yonidagi do'stining formasini brauzerda ochib, yorliqlarni (`<label>`) bosganda kursor katakka tushishini va parol yashirin nuqtacha bo'lib yozilishini tekshiradi.

### 5. Yakun (42–45 daqiqa)
- **3 ta asosiy fikr:**
  1. `<form>` anketani jamlaydi, `<label>` nom beradi, `<input>` ma'lumot oladi.
  2. `type` atributi katak turini belgilaydi (`text`, `email`, `password`, `submit`).
  3. `for` va `id` bir xil bo'lsa, forma qulay va to'g'ri ishlaydi.
- **Ixtiyoriy uyga vazifa:** [uyga-vazifa.md](./uyga-vazifa.md) bo'yicha sevimli klubga a'zo bo'lish formasini yasash.
- **Keyingi darsda (12-dars):** Ro'yxatdan tanlash (`<select>`), belgilash katakchasi (`checkbox`), tanlov tugmasi (`radio`) va katta matn oynasi (`textarea`) ni o'rganamiz!
