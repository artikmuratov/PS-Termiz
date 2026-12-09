# Dars №006: 2-amaliy dars — Tekislash va o‘rash mashqlari (`justify-content`, `align-items`, `flex-wrap`)

- **Modul:** 01-modul — HTML asoslari va Flexboxga kirish (1–22-darslar)
- **Turi:** To‘liq amaliy mustahkamlash darsi (yangi nazariya yo‘q — 4-dars ma’ruzasi davomi)
- **Davomiyligi:** 45 daqiqa
- **Maqsad:** 4-darsda o‘tilgan `justify-content`, `align-items` va `flex-wrap` xususiyatlarini mustaqil amaliy mashqlar orqali mustahkamlash.
- **Kerakli vositalar:** VS Code, Live Server, brauzer (Chrome), [slayd.html](./slayd.html), [amaliyot/index.html](./amaliyot/index.html), [amaliyot/starter.html](./amaliyot/starter.html)

---

## 45 daqiqalik amaliy dars rejasi

### 1. Tezkor takrorlash va maqsad (0–5 daqiqa)
4-darsdagi tekislash va o‘rash qoidalarini eslash:
1. `justify-content` elementlarni **asosiy o‘q** bo‘ylab joylaydi (`center`, `space-between`).
2. `align-items` elementlarni **ko‘ndalang o‘q** bo‘ylab tekislaydi (`center`).
3. `flex-wrap: wrap` sig‘magan elementlarni keyingi qatorga tushiradi.

O‘qituvchi [amaliyot/index.html](./amaliyot/index.html) namunasini ko‘rsatib, bugungi **"Misol → Sening varianting"** 3 darajali mashqini tushuntiradi.

### 2. Mustaqil amaliyot: 3 darajali mashqlar (5–35 daqiqa — 30 daqiqa)
*(O‘quvchilar [amaliyot/starter.html](./amaliyot/starter.html) faylida yakka yoki juftlikda ishlaydi; o‘qituvchi zal bo‘ylab yurib yordam beradi.)*

- **1-daraja (Oson — 10 daqiqa): Markazdagi salomlashuv kartasi**
  - *Sening varianting:* `.my-welcome` konteyneriga `display: flex; flex-direction: column; justify-content: center; align-items: center; gap: 8px;` yozib, salomlashuv matni va tugmasini qutining qoq o‘rtasiga joylash.
- **2-daraja (O‘rta — 12 daqiqa): Mavzu yorliqlari (`flex-wrap`)**
  - *Sening varianting:* `.my-tags` konteyneriga `display: flex; flex-wrap: wrap; gap: 10px;` yozib, kamida 8 ta sevimli mavzu yorlig‘ini qo‘shish va oynani toraytirib tekshirish.
- **3-daraja ("Yulduzcha" — 8 daqiqa, tez bitirganlar uchun): Yuqori menyu paneli (`space-between`)**
  - *Sening varianting:* `.my-navbar` ga `display: flex; justify-content: space-between; align-items: center;` yozib, chapda klub nomi, o‘ngda esa tugma joylashtirish.

### 3. Juftlik tekshiruvi (35–42 daqiqa)
O‘quvchilar yonidagi do‘stining `starter.html` natijasini brauzerda tekshiradi:
- [ ] Salomlashuv kartasidagi matn va tugma qoq o‘rtada turibdi.
- [ ] Mavzu yorliqlari tor joyda keyingi qatorga tushyapti (`flex-wrap: wrap`).
- [ ] Yuqori menyu paneli ikki chetga tekis yoyilgan.

### 4. Yakun va baholash (42–45 daqiqa)
- Barcha darajalarni bajargan o‘quvchilarga **"Tekislash ustasi"** yulduzchasini berish.
- **Keyingi darsda (7-dars — 3-amaliy dars):** Flexbox bo‘yicha yakuniy amaliy mashg‘ulot — *Klub a’zolari kartalari* va *O‘yin hisob paneli* ni yasaymiz!
