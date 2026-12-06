# Dars №010: Audio, video va YouTube (`<audio>`, `<video>`, `<iframe>`)

- **Modul:** 01-modul — HTML asoslari (1–18-darslar)
- **Davomiyligi:** 45 daqiqa
- **Maqsad:** audio, video va YouTube videosini sahifaga joylashni; `<audio>`, `<video>`, `<iframe>`, `controls`, `poster` va `<source>` vazifalarini tushunish.
- **Kerakli vositalar:** VS Code, Live Server, brauzer, [slayd.html](./slayd.html), [amaliyot/index.html](./amaliyot/index.html), [video posteri rasmi](./amaliyot/media/poster-audio-video.png), [Video namunasi](./amaliyot/media/video.mp4)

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
  - `<video controls width="320" poster="media/poster-audio-video.png">` — video oynasini, uning kengligini va boshlanishidan oldin ko'rinadigan muqova rasmini belgilaydi.
  - `<source src="media/audio.mp3" type="audio/mpeg">` yoki `<source src="media/video.mp4" type="video/mp4">` — fayl yo'li va turini ko'rsatadi. `src` manzil, `type` esa fayl turi.
  - `loop` — tugagach boshidan qayta qo'yadi; `muted` — ovozni o'chiradi. Video namunasida ovoz bor: `muted`ni vaqtincha qo'shib, farqini eshittiring.
  - **YouTube videosini ulash (`<iframe>`):** Videoni yuklab olmasdan saytga qo'yish uchun YouTube’da **Share → Embed** orqali olinadigan `<iframe src="https://www.youtube.com/embed/...">` tegidan foydalaniladi (`<iframe>` — boshqa saytga ochilgan kichik deraza).
- **Xavfsizlik va mualliflik huquqi:** Boshqa saytlardan musiqa yoki video olayotganda ruxsat etilgan (bepul/ochiq litsenziyali) fayllardan foydalanish kerak.
- **Jonli namoyish:** 4-sahifada `audio.mp3`, 5-sahifada `video.mp4`, 8-sahifada YouTube `<iframe>` kodi qatorma-qator yozilishini ko'rsating. Har bir qator bilan natija va kod tahlili yangilanadi. Keyin [tayyor amaliy sahifani](./amaliyot/index.html) ochib, uchala media pleyerini sinab ko'ring.

### 3. Amaliyot (15–37 daqiqa — 22 daqiqa)
- **"Men yozaman" (5 daqiqa):** O'qituvchi [amaliyot/index.html](./amaliyot/index.html) faylini Live Server'da ochadi. `audio.mp3`ni eshittiradi, `video.mp4`ni ko'rsatadi va YouTube iframe oynasini ochadi. O'quvchilar `controls`, `src`, `type`, `poster` va `iframe`ni topadi.
- **"Biz yozamiz" (7 daqiqa):** O'quvchilar bilan audio tegiga `loop` qo'shing, video `width`ini va `poster` manzilini o'zgartiring, so'ng YouTube iframe'ida `title` qiymatini moslang. Har o'zgarishdan keyin natijani ko'ring.
- **"Sen yozasan" (10 daqiqa):** Har bir o'quvchi o'z sahifasiga:
  1. Sarlavha va tavsif qo'shadi.
  2. Tayyor namunadagi `<audio>` blokini ko'chirib, sarlavhasini o'zi yoqtirgan mavzuga moslaydi.
  3. `<video>` blokining `width` qiymatini 280–360 piksel orasida o'zgartiradi va `poster`ga poster rasmining manzilini yozadi.
  4. YouTube videosi uchun `<iframe>` qo'shib, `src` manziliga YouTube Embed havolasini va `title`ga video nomini yozadi.
  5. Audio va video fayllari `amaliyot/media/` papkasida turadi; fayl nomi o'zgarsa, `src` yoki `poster` manzilini ham moslaydi.
  *(Juftlikda ishlash: "haydovchi" kod yozadi, "navigator" teglarning yopilishini tekshiradi; 5 daqiqadan so'ng rollar almashadi.)*

### 4. Juftlik tekshiruvi (37–42 daqiqa)
- O'quvchilar yonidagi do'stining sahifasini brauzerda ochib, audio, video va YouTube iframe pleyerlari ishlashini tekshiradi va fikr bildiradi.

### 5. Yakun (42–45 daqiqa)
- **3 ta asosiy fikr:**
  1. Ovoz uchun `<audio>`, video uchun `<video>` tegi ishlatiladi.
  2. `controls` tugmalarni chiqaradi; `loop` qayta qo'yadi, `muted` esa ovozni o'chiradi.
  3. `<source>` media fayl manzili va turini beradi; `poster` videoga muqova rasmi qo'shadi; YouTube videosi `<iframe>`da ochiladi.
- **Ixtiyoriy uyga vazifa:** O'zingizning "Men haqimda" sahifangizga sevimli tabiat ovozi yoki qisqa video bloki qo'shib keling.
- **Keyingi darsda (11-dars):** Saytga foydalanuvchi o'z ismini va parolini kiritadigan **Formalar** (`<form>`, `<input>`) yasashni o'rganamiz!
