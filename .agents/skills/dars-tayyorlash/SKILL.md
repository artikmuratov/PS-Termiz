---
name: dars-tayyorlash
description: >-
  Web dasturlash kursi roadmapi asosida berilgan dars uchun kunlik dars rejasi,
  jonli demoli va VS Code rangli sintaksisli interaktiv HTML slayd, amaliy
  mini-dastur, 3 darajali starter shablon, Git commit va hisobot tayyorlaydi.
  Foydalanuvchi biror dars raqami yoki mavzusini tayyorlashni so'raganda ishlatiladi.
---

# Dars Tayyorlash Jarayoni (10-dars standarti asosida)

Ushbu skill loyihadagi **10-dars (`dars-010`)** tuzilmasini barcha darslar uchun asosiy shablon sifatida qabul qiladi.

## 10–12 yoshli o'quvchilar uchun didaktik qoidalar

Har bir ma'ruza, amaliy topshiriq, slayd va uy vazifasini 10–12 yoshli boshlovchilar mustaqil tushuna oladigan qilib tayyorla:

- **Til:** sodda, jonli o'zbekcha ishlat. Bir gapda bitta fikr bo'lsin; yangi atamani darhol qisqa izohla. Uzun paragraf va ortiqcha jargondan qoch.
- **Hayotiy o'xshatish:** yangi tushunchani tanish narsaga qiyosla (HTML — uyning skeleti, CSS — rang va bezak, JavaScript — tugma va harakat, `<audio>` — musiqa pleyeri, `<video>` — kichik televizor, o'zgaruvchi — yorliqli quti). O'xshatish koddagi haqiqiy vazifaga mos bo'lsin.
- **Yuklama:** 45 daqiqalik darsda nazariya 10 daqiqadan oshmasin. Har 5–10 daqiqada o'quvchi savolga javob bersin, jonli kodni ko'rsin yoki o'zi nimadir bajarsin.
- **Bosqichma-bosqich ko'rsatish:** "Men yozaman — biz yozamiz — sen yozasan" tartibidan foydalan. Har bir bosqichda natijani brauzerda ko'rsat va kod bilan natija o'rtasidagi bog'lanishni tushuntir.
- **Amaliy topshiriq:** bitta aniq va qiziqarli mini-loyiha tanla. Avval ishlaydigan kichik namuna ber (`index.html`), keyin o'quvchiga 3 darajali shablon (`starter.html`) orqali rang, matn, rasm yoki mavzuni o'zgartirib o'z variantini yasat. Keraksiz kutubxona va murakkab sozlama qo'shma.
- **Ko'rsatma:** topshiriqlarni raqamlangan, bittadan bajariladigan qadamlar bilan yoz. Har bir qadamda o'quvchi nima qilishi va ekranda nimani ko'rishi kerakligi aniq bo'lsin.
- **Tanlov va darajalar:** bolaga kamida bitta shaxsiy tanlov ber (sevimli rang, hayvon, o'yin, musiqa yoki qahramon). Asosiy vazifa hamma bajara oladigan bo'lsin; "Yulduzcha" (3-daraja) tez tugatganlar uchun ixtiyoriy bo'lsin.
- **Mustaqillik:** topshiriqda qaysi faylni ochish, qayerga yozish va qanday tekshirishni aniq yoz. O'quvchidan hali o'rgatilmagan bilimni talab qilma.

---

Foydalanuvchi biror darsni (masalan, `"11-darsni tayyorla"` yoki `"Formalar darsini tayyorla"`) so'raganda quyidagi 5 bosqichni ketma-ket bajar:

## 1-bosqich: Roadmapdan mavzuni aniqlash
1. [Web dasturlash kursi — Roadmap (12 yoshli o'quvchilar uchun).md](../../../Web%20dasturlash%20kursi%20—%20Roadmap%20(12%20yoshli%20o'quvchilar%20uchun).md) faylidan kerakli modul va dars qatorini top.
2. Dars raqami (`YYY`), modul raqami (`XX`), nazariya (N), amaliyot (A) va mini-loyiha talablarini ajratib ol.
3. *(Ixtiyoriy)* Agar muhitda NotebookLM MCP ulangan bo'lsa, mavzu bo'yicha qiziqarli fakt yoki misollar qidir.

## 2-bosqich: Kunlik dars rejalari (Asosiy + Mustahkamlash)
1. `darslar/modul-XX/dars-YYY/` papkasini yarat.
2. [dars-rejasi-shablon.md](./resources/dars-rejasi-shablon.md) asosida `dars-rejasi.md` (**1-kun: asosiy dars, 45 daqiqa**) faylini yoz:
   - `0–5 daqiqa`: Qizdirish (o'tgan darsdan 3 ta tezkor savol)
   - `5–15 daqiqa`: Nazariya (maksimum 10 daqiqa, hayotiy o'xshatish + slaydning 4–5-sahifalaridagi **jonli demo** namoyishi)
   - `15–37 daqiqa`: Amaliyot ("Men yozaman — biz yozamiz — sen yozasan")
   - `37–42 daqiqa`: Juftlik tekshiruvi (yonidagi do'stining sahifasini brauzerda tekshirish)
   - `42–45 daqiqa`: Yakun (3 ta asosiy fikr + ixtiyoriy uy vazifasi + keyingi dars anonsi)
3. [amaliy-dars-rejasi-shablon.md](./resources/amaliy-dars-rejasi-shablon.md) asosida `amaliy-dars-rejasi.md` (**2-kun: to'liq amaliy mustahkamlash darsi, 45 daqiqa**) faylini yoz:
   - Yangi nazariya bo'lmasin; butun 45 daqiqa oldingi darsni mustahkamlashga qaratilsin (`0–5` tezkor takrorlash, `5–35` 3 darajali amaliy topshiriqlar: Oson → O'rta → Yulduzcha, `35–42` juftlik tekshiruvi, `42–45` baholash).

## 3-bosqich: Interaktiv HTML slayd yaratish (`10-dars` shabloni)
[slayd-shablon.html](./resources/slayd-shablon.html) andozasidan foydalanib, tashqi kutubxonalarsiz (offline ham ishlaydigan) `darslar/modul-XX/dars-YYY/slayd.html` faylini yarat. Slayd quyidagi standartlarga qat'iy javob bersin:

1. **Slaydlar tuzilmasi (kamida 7–8 slayd):**
   - **1-slayd:** Mavzu nomi, modul va qisqa kirish (`tip` blokida bugungi mini-loyiha maqsadi).
   - **2-slayd:** Qizdirish savollari (o'tgan dars bo'yicha 3 ta savol).
   - **3-slayd (Hayotiy o'xshatish + Umumiy starter kod):** `.grid-2` ichidagi har bir `.box` da:
     - Sarlavha (`<h3>`) va qisqa hayotiy o'xshatish (`<p>`).
     - **Shu `.box` ning o'zining ichida, tagidan** VS Code rangli sintaksisli umumiy (starter) kodi (`<pre>` va `.tok-punc`, `.tok-tag`, `.tok-attr`, `.tok-str`, `.tok-text` klasslari bilan; alohida kod qutisi ochilmasin).
   - **4- va 5-slaydlar (Live Demo — `.live-slide`):**
     - Chap panel: `HTML · amaliyot/index.html`, `↻ Qayta ko'rsat` tugmasi, `● LIVE` belgisi va `<pre class="live-code"><code>` maydoni.
     - Kod qatorma-qator yozilib (`typeNextCharacter`), **`highlightHtml()` orqali jonli ravishda VS Code ranglariga** bo'yalsin.
     - Kodning har bir qismida yashil kursiv **HTML/JS/CSS izohlari** (`.tok-comment`, masalan `<!-- ... -->`) yozilsin — alohida pastki tahlil qutisi qo'yilmasin.
     - O'ng panel: `Brauzerdagi natija` (`.live-preview`) va `.demo-status` — har bir kod qatori yozilishi bilan jonli yangilanib borsin.
   - *(Ixtiyoriy qo'shimcha namuna slaydi)*: Agar mavzuda rasm/video/komponent namunasini alohida ko'rsatish kerak bo'lsa, 6-slayd sifatida qo'sh.
   - **Amaliyot slaydi:** "Men yozaman — biz yozamiz — sen yozasan" bosqichlari va `<a href="amaliyot/index.html" target="_blank">` / `<a href="amaliyot/starter.html" target="_blank">` havolalari.
   - **Yakun slaydi:** 3 ta asosiy xulosa va keyingi dars anonsi.
2. **Navigatsiya va URL sinxronizatsiyasi:**
   - Klaviatura (`←` / `→` / `Space`) va `Oldingi` / `Keyingi` tugmalari ishlasin (`button, a, audio, video, input, textarea` ustida `Space` slayd almashtirmasin).
   - URL query parametri (`?sahifa=N`) bilan sinxronlansin (`getSlideFromUrl`, `history.pushState` / `replaceState`, `popstate`) — sahifa yangilanganda (refresh) yoki orqaga qaytganda foydalanuvchi o'sha slaydda qolsin.

## 4-bosqich: Amaliy mini-dastur va topshiriqlar tayyorlash
1. `darslar/modul-XX/dars-YYY/amaliyot/` papkasida quyidagi 2 ta faylni yarat:
   - `index.html` — brauzerda darhol ishlaydigan tayyor namuna ("Men yozaman" bosqichi uchun, o'zbekcha izohlar bilan).
   - [starter-shablon.html](./resources/starter-shablon.html) asosida `starter.html` — **keyingi 45 daqiqalik mustahkamlash darsi** uchun **"Misol → Sening varianting"** tamoyilidagi 3 darajali fayl: har bir darajada (1-Oson, 2-O'rta, 3-Yulduzcha) tayyor ishlaydigan misol (`.example`) va uning tagida o'quvchi o'z variantini yozishi uchun aniq joy (`.todo` + `<!-- SENING VARIANTING -->`) beriladi.
2. [uyga-vazifa-shablon.md](./resources/uyga-vazifa-shablon.md) asosida `darslar/modul-XX/dars-YYY/uyga-vazifa.md` faylini yarat (15–20 daqiqada mustaqil bajariladigan vazifa, "Yulduzcha" qo'shimcha shart va "O'zingni tekshir" cheklisti bilan).

## 5-bosqich: Katalog, Git va Hisobot
1. Agar loyihaning ildizida `index.html` va `README.md` jadvallari mavjud bo'lsa, yangi tayyorlangan dars havolalarini (`slayd.html`, `amaliyot/index.html`, `amaliyot/starter.html`, rejalar, vazifa, hisobot) ularga ham qo'sh.
2. `git status` va `git add darslar/modul-XX/dars-YYY/` orqali fayllarni qo'shib, `git commit -m "dars-YYY: <mavzu>"` bajar.
3. `git remote -v` ni tekshir: agar `origin` mavjud bo'lsa `git push` qil; bo'lmasa lokal commit hash (`git rev-parse --short HEAD`) ni ol.
4. [hisobot-shablon.md](./resources/hisobot-shablon.md) asosida `darslar/modul-XX/dars-YYY/hisobot.md` faylini yarat (hisobotni ham commit/push qil).
5. Foydalanuvchiga kunlik dars rejasi xulosasini, yaratilgan fayllar havolalarini va slayd/amaliyotni ochish ko'rsatmasini taqdim et.
