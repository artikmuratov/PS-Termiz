# Dars №009: Jadvallar (`<table>`, `<tr>`, `<td>`, `<th>`)

- **Modul:** 01-modul — HTML asoslari (1–18-darslar)
- **Davomiyligi:** 45 daqiqa
- **Maqsad:** Veb-sahifada `<table>`, `<tr>`, `<th>` va `<td>` teglari yordamida tartibli jadval yaratishni hamda `<thead>`, `<tbody>`, `colspan`, `rowspan` tushunchalarini sodda darajada qo'llashni o'rganish.
- **Kerakli vositalar:** VS Code, Live Server, Google Chrome, [slayd.html](./slayd.html), [amaliyot/index.html](./amaliyot/index.html), [amaliyot/xatoni-top.html](./amaliyot/xatoni-top.html)

---

## 45 daqiqalik dars rejasi

### 1. Qizdirish (0–5 daqiqa)
O'tgan 8-dars ("Men haqimda" mini-loyihasi, ro'yxatlar va havolalar) bo'yicha 3 ta tezkor savol:
1. Tartibli (raqamlangan) ro'yxat yaratish uchun qaysi teg ishlatiladi? (`<ol>`)
2. Boshqa sahifaga o'tadigan havola (ssilka) qaysi teg bilan yoziladi? (`<a>`)
3. Ro'yxatlar oddiy matn uchun qulay, lekin maktab **dars jadvalini** (kunlar, soatlar, fanlar) qanday chiroyli va ustunli qilib ko'rsatamiz? *(Jadval orqali!)*

### 2. Nazariya (5–15 daqiqa — maksimum 10 daqiqa)
- **Hayotiy o'xshatish:**
  - `<table>` — bu **katakli daftar varag'i** yoki **maktab dars jadvali ramkasi** (butun jadval shu teg ichida turadi).
  - `<tr>` (*table row*) — bu jadvalning **bitta gorizontal qatori** (xuddi daftarning bir qatori).
  - `<th>` (*table header*) — bu **ustun sarlavhasi** katakchasi (masalan: *Kun*, *1-soat*, *2-soat* — qalin va markazda ko'rinadi).
  - `<td>` (*table data*) — bu **oddiy ma'lumot katakchasi** (masalan: *Matematika*, *Ingliz tili*).
- **Asosiy tuzilma va qo'shimcha tushunchalar:**
  - Jadval qismlari: `<thead>` (sarlavha qatori uchun) va `<tbody>` (asosiy ma'lumot qatorlari uchun).
  - Kataklarni birlashtirish (sodda ko'rinishda): `colspan="2"` (yonma-yon 2 ta katakni birlashtirish, masalan "Tanaffus" yozuvi uchun) va `rowspan="2"` (ustma-ust 2 ta katakni birlashtirish).
- **Jonli namoyish:** O'qituvchi ekranda 2 qatorli kichik jadval (`<table>`, `<tr>`, `<th>`, `<td>`) yozib, brauzerda kataklar qanday joylashishini ko'rsatadi.

### 3. Amaliyot (15–37 daqiqa — 22 daqiqa)
- **"Men yozaman" (5 daqiqa):** O'qituvchi [amaliyot/index.html](./amaliyot/index.html) faylini Live Server'da ochib, tayyor **"Mening dars jadvalim"** sahifasini hamda `<tr>`, `<th>`, `<td>` teglarining qanday ishlashini tushuntiradi.
- **"Biz yozamiz" (7 daqiqa):** O'quvchilar bilan birgalikda jadvalga yangi kun (masalan, *Payshanba*) qatori (`<tr>`) qo'shiladi va bitta fan nomi o'zgartiriladi.
- **"Sen yozasan" (10 daqiqa):** Har bir o'quvchi o'z sahifasiga:
  1. Sarlavha qatorida (`<tr>` ichida `<th>`) kamida 3 ta ustun (*Kun*, *1-dars*, *2-dars*) yozadi.
  2. Kamida 3 ta kun uchun ma'lumot qatorlari (`<tr>` ichida `<td>`) yaratadi.
  *(Juftlikda ishlash: "haydovchi" kod yozadi, "navigator" har bir `<tr>` da kataklar soni teng ekanini tekshiradi; 5 daqiqadan so'ng rollar almashadi.)*

### 4. Mini-ish / "Xatoni top" o'yini (37–42 daqiqa)
- O'quvchilar [amaliyot/xatoni-top.html](./amaliyot/xatoni-top.html) faylidagi **3 ta ataylab qilingan xatoni** topishadi:
  1. Qator tegi yopilmagan (`</tr>` tushib qolgan).
  2. Sarlavha katagi (`<th>`) yoki ma'lumot katagi (`<td>`) noto'g'ri joyda / noto'g'ri tartibda ishlatilgan.
  3. Qatorlardagi ustunlar (`<td>`) soni sarlavhadagi ustunlar soniga mos kelmay qolgan (yoki `<table>` dan tashqarida qolib ketgan).
- Birinchi bo'lib 3 ta xatoni tuzatgan o'quvchiga **"Xato ovchisi"** nishoni (yulduzcha) beriladi.

### 5. Yakun (42–45 daqiqa)
- **3 ta asosiy fikr:**
  1. Jadval `<table>` ichida quriladi va har bir qator `<tr>` bilan ochiladi.
  2. Sarlavha katagi uchun `<th>`, oddiy ma'lumot katagi uchun `<td>` ishlatiladi.
  3. Jadval chiroyli chiqishi uchun har bir qatordagi kataklar soni bir-biriga mos bo'lishi kerak.
- **Ixtiyoriy uyga vazifa:** O'zingizning 5 kunlik maktab dars jadvalingizni HTML jadval ko'rinishida yozib keling.
- **Keyingi darsda (10-dars):** Sahifaga musiqa pleyeri va video oynasi qo'shadigan **Audio va video** (`<audio>`, `<video>`) teglarini o'rganamiz!
