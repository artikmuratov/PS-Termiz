# Dars №010: Audio va video (`<audio>`, `<video>`)

- **Modul:** 01-modul — HTML asoslari (1–18-darslar)
- **Davomiyligi:** 45 daqiqa
- **Maqsad:** `<audio>` va `<video>` orqali media qo'shishni hamda `controls`, `loop`, `muted`, `poster` va `<source>` vazifalarini tushunish.
- **Kerakli vositalar:** VS Code, Live Server, brauzer, [slayd.html](./slayd.html), [amaliyot/index.html](./amaliyot/index.html), [multfilm avatar rasmi](./amaliyot/media/avatar-salomlashuv.png), [10 soniyalik video](./amaliyot/media/salomlashuv-10-soniya.mp4), [xatoni top mashqi](./amaliyot/xatoni-top.html)

---

## 45 daqiqalik dars rejasi

### 1. Qizdirish (0–5 daqiqa)
O'tgan 9-dars ("Jadvallar") bo'yicha 3 ta tezkor savol:
1. HTML da jadval ochish uchun qaysi teg ishlatiladi? (`<table>`)
2. Jadvalning bitta qatorini yaratish uchun-chi? (`<tr>`)
3. Sarlavha katakchasi (`<th>`) oddiy katakchadan (`<td>`) nimasi bilan farq qiladi? (Qalin va markazda chiqadi)

### 2. Nazariya (5–15 daqiqa — maksimum 10 daqiqa)
- **Hayotiy o'xshatish:**
  - `<audio>` — bu cho'ntagingizdagi **musiqa pleyeri**.
  - `<video>` — bu sahifadagi **kichik televizor**.
  - `controls` atributi — bu **pult va tugmalar** (Play, Pause, ovoz balandligi). Uni qo'shganda brauzer media boshqaruv tugmalarini ko'rsatadi; tegsiz esa o'quvchi odatda ijroni boshqara olmaydi.
- **Asosiy teglar va atributlar:**
  - `<audio controls>` — ovoz pleyerini va boshqaruv tugmalarini chiqaradi.
  - `<video controls width="320" poster="media/avatar-salomlashuv.png">` — video oynasini, uning kengligini va boshlanishidan oldin ko'rinadigan muqova rasmini belgilaydi.
  - `<source src="media/namuna-ohang.wav" type="audio/wav">` yoki `<source src="media/salomlashuv-10-soniya.mp4" type="video/mp4">` — fayl yo'li va turini ko'rsatadi. `src` manzil, `type` esa fayl turi.
  - `loop` — tugagach boshidan qayta qo'yadi; `muted` — ovozni o'chiradi. Video namunasida ovoz bor: `muted`ni vaqtincha qo'shib, farqini eshittiring.
- **Xavfsizlik va mualliflik huquqi:** Boshqa saytlardan musiqa yoki video olayotganda ruxsat etilgan (bepul/ochiq litsenziyali) fayllardan foydalanish kerak.
- **Jonli namoyish:** 4-sahifada audio, 5-sahifada video kodi qatorma-qator yozilishini ko'rsating. Har bir qator bilan o'ng tomondagi natija va kod tahlili ham yangilanadi: teg, atribut, fayl manzili, fayl turi va yopuvchi teg alohida tushuntiriladi. Har ikki slaydda animatsiyani qayta boshlash tugmasi bor. Keyin [tayyor amaliy sahifani](./amaliyot/index.html) ochib, ohang va 10 soniyalik videoni ko'ring hamda eshiting.

### 3. Amaliyot (15–37 daqiqa — 22 daqiqa)
- **"Men yozaman" (5 daqiqa):** O'qituvchi [amaliyot/index.html](./amaliyot/index.html) faylini Live Server'da ochadi. Audio tugmasini bosib namuna ohangini eshittiradi, rasmni va videoni ko'rsatadi. O'quvchilar `controls`, `src`, `type` va `poster`ni topadi.
- **"Biz yozamiz" (7 daqiqa):** O'quvchilar bilan audio tegiga `loop` qo'shib ohangni qayta ijro qildiring; video `width`ini o'zgartiring; `poster` manzilini avatar rasmi bilan bog'lang. Har o'zgarishdan keyin brauzerda natijani ko'ring.
- **"Sen yozasan" (10 daqiqa):** Har bir o'quvchi o'z sahifasiga:
  1. Sarlavha va tavsif qo'shadi.
  2. Tayyor namunadagi `<audio>` blokini ko'chirib, sarlavhasini o'zi yoqtirgan mavzuga moslaydi.
  3. `<video>` blokining `width` qiymatini 280–360 piksel orasida o'zgartiradi va `poster`ga avatar rasmining manzilini yozadi.
  4. Fayllar `amaliyot/media/` papkasida turadi; fayl nomi o'zgarsa, `src` yoki `poster` manzilini ham moslaydi.
  *(Juftlikda ishlash: "haydovchi" kod yozadi, "navigator" teglarning yopilishini tekshiradi; 5 daqiqadan so'ng rollar almashadi.)*

### 4. Mini-ish / "Xatoni top" o'yini (37–42 daqiqa)
- O'quvchilar [amaliyot/xatoni-top.html](./amaliyot/xatoni-top.html) faylidagi **3 ta ataylab qilingan xatoni** topishadi:
  1. `controls` atributi tushib qolgan (audio boshqaruv tugmalari ko'rinmayapti).
  2. `<source>` ichida `src` o'rniga `scr` deb xato yozilgan.
  3. `<video>` tegi yopilmagan (`</video>` yo'q).
- Birinchi bo'lib 3 ta xatoni tuzatgan o'quvchiga **"Xato ovchisi"** nishoni (yulduzcha) beriladi.

### 5. Yakun (42–45 daqiqa)
- **3 ta asosiy fikr:**
  1. Ovoz uchun `<audio>`, video uchun `<video>` tegi ishlatiladi.
  2. `controls` tugmalarni chiqaradi; `loop` qayta qo'yadi, `muted` esa ovozni o'chiradi.
  3. `<source>` media fayl manzili va turini beradi; `poster` videoga muqova rasmi qo'shadi.
- **Ixtiyoriy uyga vazifa:** O'zingizning "Men haqimda" sahifangizga sevimli tabiat ovozi yoki qisqa video bloki qo'shib keling.
- **Keyingi darsda (11-dars):** Saytga foydalanuvchi o'z ismini va parolini kiritadigan **Formalar** (`<form>`, `<input>`) yasashni o'rganamiz!
