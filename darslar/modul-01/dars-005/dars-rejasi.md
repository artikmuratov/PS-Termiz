# Dars №005: Amaliy mustahkamlash — Qator va ustun maketlari (`row`, `column`, `gap`)

- **Modul:** 01-modul — HTML asoslari va Flexboxga kirish (1–22-darslar)
- **Turi:** To‘liq amaliy mustahkamlash darsi (yangi nazariya yo‘q)
- **Davomiyligi:** 45 daqiqa
- **Maqsad:** 4-darsda o‘tilgan `display: flex`, `flex-direction` (`row` / `column`) va `gap` xususiyatlarini mustaqil kod yozish va maket tuzish orqali mustahkamlash.
- **Kerakli vositalar:** VS Code, Live Server, brauzer (Chrome), [slayd.html](./slayd.html), [amaliyot/index.html](./amaliyot/index.html), [amaliyot/starter.html](./amaliyot/starter.html)

---

## 45 daqiqalik amaliy dars rejasi

### 1. Tezkor takrorlash va maqsad (0–5 daqiqa)
4-darsdagi 3 ta asosiy qoidani eslash:
1. `display: flex` har doim **ota konteynerga** yoziladi.
2. `flex-direction: row` — elementlarni **qator** (gorizontal), `column` — **ustun** (vertikal) qilib teradi.
3. `gap` — elementlar orasidagi bo‘shliqni bir xil saqlaydi.

O‘qituvchi [amaliyot/index.html](./amaliyot/index.html) namunasini ko‘rsatib, bugungi **"Misol → Sening varianting"** 3 darajali mashqini tushuntiradi.

### 2. Mustaqil amaliyot: 3 darajali mashqlar (5–35 daqiqa — 30 daqiqa)
*(O‘quvchilar [amaliyot/starter.html](./amaliyot/starter.html) faylida yakka yoki juftlikda ishlaydi; o‘qituvchi zal bo‘ylab yurib yordam beradi.)*

- **1-daraja (Oson — 10 daqiqa): Haftalik mashg‘ulotlar tasmasi (`row`)**
  - *Tayyor misol:* 5 kun (*Dushanba*–*Juma*) yonma-yon turgan `.week-namuna` qatori.
  - *Sening varianting:* `.my-week` klassiga `display: flex; flex-direction: row; gap: 12px;` yozib, 5 kunlik o‘z mashg‘ulotlar tasmasini (kun nomi + sevimli mashg‘ulot) tuzish.
- **2-daraja (O‘rta — 12 daqiqa): Sayohat marshruti (`column`)**
  - *Tayyor misol:* 3 ta bekat ustma-ust joylashgan `.route-namuna` ro‘yxati.
  - *Sening varianting:* `.my-route` klassiga `display: flex; flex-direction: column; gap: 12px;` yozib, 4 bekatli orzu qilgan sayohat marshrutini (*1-bekat*, *2-bekat*, *3-bekat*, *4-bekat* va qisqa izoh) yaratish.
- **3-daraja ("Yulduzcha" — 8 daqiqa, tez bitirganlar uchun): Ikki kunlik dars jadvali (`row` + `column`)**
  - *Tayyor misol:* Tashqi konteyneri `row` (2 ta kun yonma-yon), ichki konteyneri `column` (fanlar ustma-ust) bo‘lgan `.schedule-namuna` maketi.
  - *Sening varianting:* `.my-schedule` ni `row`, uning ichidagi `.my-day-list` larni `column` qilib, ikki kunlik mini dars jadvalini tuzish!

### 3. Juftlik tekshiruvi (35–42 daqiqa)
O‘quvchilar yonidagi do‘stining `starter.html` natijasini brauzerda tekshiradi:
- [ ] Haftalik mashg‘ulotlar tasmasi gorizontal qatorda (`row`) chiqadi.
- [ ] Sayohat marshruti vertikal ustunda (`column`) terilgan.
- [ ] Barcha kartalar orasida `gap` orqali bir xil masofa bor.
- [ ] 3-darajada `row` va `column` birgalikda to‘g‘ri ishlatilgan.

### 4. Yakun va baholash (42–45 daqiqa)
- Topshiriqlarni to‘liq bajargan o‘quvchilarga **"Maket ustasi"** yulduzchasini berish.
- 1–2 ta eng qiziqarli sayohat marshrutini ekranda ko‘rsatib maqtash.
- **Keyingi darsda (6-dars — 2-amaliy dars):** Yangi nazariya bo‘lmaydi — `justify-content`, `align-items` va `flex-wrap` bo‘yicha amaliy mashg‘ulot (*Markazdagi salomlashuv kartasi* va *Mavzu yorliqlari*) bajaramiz!
