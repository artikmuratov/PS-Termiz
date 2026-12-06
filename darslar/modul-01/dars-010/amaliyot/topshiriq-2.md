# 10-dars — Ikkinchi amaliy topshiriq

## Mening mini-telekanalim

Bugun `<audio>`, `<video>` va `<iframe>` teglaridan foydalanib, o‘zingning kichik **mini-telekanaling** sahifasini noldan yig‘ib chiqasan. Masalan: *Kosmos TV*, *Futbol kanali*, *O‘yinlar olami* yoki *Tabiat sirlari*.

- **Vaqt:** 45 daqiqa
- **Tayyor namuna:** [namuna-2.html](./namuna-2.html)
- **Ochadigan fayl:** [starter.html](./starter.html)
- **Audio (jingl):** `media/namuna-ohang.wav` (yoki `media/audio.mp3`)
- **Video (salomlashuv):** `media/salomlashuv-10-soniya.mp4`
- **Video muqovasi:** `media/avatar-salomlashuv.png`

Yangi nazariya yo‘q — kecha o‘rgangan teglaringni endi o‘z qo‘ling bilan yozib mustahkamlaysan.

## Ish tartibi

### 1. Boshlash — 0–5 daqiqa

1. Brauzerda [namuna-2.html](./namuna-2.html) faylini ochib, yakuniy natija qanday ko‘rinishini ko‘r.
2. VS Code’da [starter.html](./starter.html) faylini och va brauzerda ham ishga tushir.

### 2. Oson — 5–15 daqiqa (Kanal nomi va jingli)

1. `<header>` ichidagi `<h1>` ga o‘z kanaling nomini, `<p>` ga esa qisqa shiorini yoz.
2. 1-bosqich izohi ostiga `<audio controls>` va `<source src="media/namuna-ohang.wav" type="audio/wav">` teglarini yoz.
3. Brauzerni yangilab, Play tugmasini bosib kanal jinglini tingla.

**Natija:** sahifada sening kanaling nomi va ishlaydigan audio pleyer chiqadi.

### 3. O‘rta — 15–25 daqiqa (Boshlovchi salomlashuvi)

1. 2-bosqich izohi ostiga `<video controls width="640" poster="media/avatar-salomlashuv.png">` tegini yoz.
2. Ichiga `<source src="media/salomlashuv-10-soniya.mp4" type="video/mp4">` qo‘sh.
3. Brauzerda avval muqova rasmi ko‘rinishini, so‘ng Play bosilganda video yurishini tekshir.

**Natija:** boshlovchining 10 soniyalik salomlashuv videosi muqova rasmi bilan ishlaydi.

### 4. Yulduzcha — 25–35 daqiqa (YouTube efiri va bezak)

1. 3-bosqich izohi ostiga `<iframe>` tegini yozib, `src` ga YouTube Embed manzilini (`https://www.youtube-nocookie.com/embed/dQw4w9WgXcQ` yoki ustoz bergan havolani) joyla.
2. `title` va `allowfullscreen` atributlarini qo‘shishni unutma.
3. Agar vaqting qolsa, CSS ichidan `body` ning `background-color` yoki `header` ning `linear-gradient` ranglarini kanaling uslubiga mosla.

**Natija:** sahifada YouTube ko‘rsatuvi ham ishlaydi, kanal o‘zing xohlagan rangda ko‘rinadi.

### 5. Juftlik tekshiruvi — 35–42 daqiqa

Do‘sting bilan sahifalaringizni almashing va tekshiring:

- [ ] Kanal nomi va shiori yozilgan.
- [ ] `<audio controls>` bilan jingl ovozi chiqadi.
- [ ] `<video controls>` muqova rasmi (`poster`) bilan ochiladi va ishlaydi.
- [ ] `<iframe>` orqali YouTube oynasi ko‘rinadi.
- [ ] Sahifa matnlari aniq va o‘qishga qulay.

### 6. Yakun — 42–45 daqiqa

Bir gap bilan ayt: kanalingdagi qaysi media fayllar kompyuteringdan, qaysi biri esa internetdan ochildi?
