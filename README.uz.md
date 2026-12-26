# Do'kon, dorixona va restoran uchun POS tizimi

[Русский](README.md) · **O'zbekcha**

Kassa, ombor, smena, retsept va hisobotlar bitta tizimda. Server do'konning o'zida turadi, kassalar unga ichki tarmoq orqali ulanadi. Ishlash uchun internet kerak emas.

![Kassa oynasi: rasmli mahsulotlar, tortib sotiladigan tovarlar va muddat ogohlantirishi bilan savat](images/kassa.png)

> Kod yopiq. Bu yerda faqat tavsif va ekran suratlari bor. Suratlardagi do'kon, mahsulotlar, odamlar va summalar o'ylab topilgan.

## Nima qila oladi

**Kassa**

- Nomi bo'yicha qidiruv, shtrix-kod skaneri, F1–F7 tezkor tugmalar
- Tortib sotiladigan tovar: og'irlik tarozidan yoki yorliqdagi shtrix-koddan olinadi
- Naqd, karta, Payme, Click, Uzum: bitta chekni bir necha usulda to'lash mumkin, qaytimni tizim hisoblaydi
- Chegirma, chekning bir qismini qaytarish, kattaning tasdig'i bilan bekor qilish

**Ombor va yaroqlilik muddati**

- Kirim, hisobdan chiqarish, inventarizatsiya, ko'chirish, ta'minotchiga qaytarish
- Muddati oldin tugaydigan partiya birinchi sotiladi
- Muddati o'tgan tovarni sotib bo'lmaydi, muddati yaqin bo'lsa kassir ogohlantirishni ko'radi

**Restoran**

- Zal va stollar, stolga buyurtma, hisobni bo'lish, mehmonni boshqa stolga o'tkazish
- Oshxona ekrani: nima tayyorlash kerak va qancha kutilmoqda
- Retsept: taom tannarxi mahsulotlardan hisoblanadi, sotilganda mahsulotlar ombordan yechiladi

**Smena va hisobotlar**

- Smenani ochish va yopish, inkassatsiya, PDF ko'rinishidagi Z-hisobot, farq darhol ko'rinadi
- 12 ta hisobot: savdo, foyda, to'lov turlari, qaytarishlar, muddatlar va boshqalar
- Excel, PDF va CSV ga yuklab olish

**Xodimlar va ruxsatlar**

- 9 ta rol, ruxsatlar 26 bo'limning har biri uchun alohida sozlanadi
- QR-beyj bilan kirish, kelish va ketish hisobi
- Harakatlar jurnali, 5 marta xato paroldan keyin bloklash

**Chop etish**

- Chek, oshxona buyurtmasi va shtrix-kodli yorliq tarmoq printerida chiqadi
- Printer javob bermasa, chek navbatda qoladi va qayta chop etiladi

## Ekranlar

| To'lov va qaytim | Boshqaruv paneli |
|---|---|
| ![Qaytim ko'rsatilgan to'lov oynasi](images/tolov.png) | ![Tushum, foyda, ogohlantirishlar va 30 kunlik grafik](images/boshqaruv.png) |
| **Yaroqlilik muddati** | **Savdo hisoboti** |
| ![Muddati yaqin partiyalar](images/muddat.png) | ![Bir oylik kunma-kun savdo](images/savdo.png) |
| **Smena: kassa hisobi** | **Rollar bo'yicha ruxsatlar** |
| ![Yopilgan smena kartochkasi](images/smena.png) | ![To'qqiz rol uchun ruxsatlar jadvali](images/ruxsat.png) |
| **Zal va stollar** | **Oshxona ekrani** |
| ![Bo'sh va band stollar](images/zal.png) | ![Kutish vaqti bilan taomlar navbati](images/oshxona.png) |
| **Retsept va tannarx** | **Mahsulot va yorliq** |
| ![Osh tarkibi va hisoblangan tannarx](images/retsept.png) | ![Yorliqli mahsulot kartochkasi](images/mahsulot.png) |
| **Qorong'i mavzu** | **Chek** |
| ![Qorong'i mavzudagi boshqaruv paneli](images/qorongi.png) | ![Chek qog'ozda shunday ko'rinadi](images/chek.png) |

Tizim o'zbek va rus tillarida ishlaydi. Kassa rus tilida mana shunday:

![Rus tilidagi kassa oynasi](images/kassa_ru.png)

## Qanday qurilgan

- **Server:** Python, Django 5, PostgreSQL
- **Kassa oynasi:** React, TypeScript
- **Ofis qismi:** Django Templates, htmx, Alpine.js
- **Tarozi:** kassadagi alohida dastur, haqiqiy CAS tarozisida sinalgan
- **Narxni faqat server hisoblaydi:** kassa tovar va miqdorni yuboradi, shuning uchun brauzerda narxni o'zgartirib bo'lmaydi
- **Tekshiruv:** 2300 dan ortiq avtotest
- **Zaxira nusxa:** har kecha
- Claude Code yordamida ishlab chiqyapman

## Loyiha holati

Versiya 0.4.2, ishlab chiqish davom etmoqda. Bosh ofis bilan ma'lumot almashish va zaxira server hali tekshiruvda.

Tizim fiskal chek chiqarmaydi. Ichki hisob varaqasi chop etiladi, fiskal chek alohida kassa apparatida uriladi.

## Muallif va aloqa

**Qodir Maxamadjonov**, Toshkent viloyati

- Telegram: [@HpPandorra8881](https://t.me/HpPandorra8881)
- Email: [maxamadjonovqodir@gmail.com](mailto:maxamadjonovqodir@gmail.com)
