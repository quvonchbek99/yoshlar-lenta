# Texnikum yoshlar lentasi

Toshkent tuman 1-son texnikumi Yoshlar ittifoqi tadbirlari lentasi. Statik sayt, server kerak emas.
Nusxasi texnikum1son.uz/yoshlar/ da chiqadi: uni texnikum1son reposi har soatda shu yerdan oladi.

## Fayllar
- `index.html` — saytning o'zi (dizayn va bo'limlar)
- `data.json` — matnlar, lavhalar, nominatsiyalar, bog'lanish
- `images/` — rasm va boshqa media
- `scripts/sync_telegram.py` — Telegram kanalidan lavhalarni oladi

## Muhim qoidalar
- `telegram-sync.yml` har 6 soatda `data.json` dagi `reels` ro'yxatini yangilaydi. Ish oldidan `git pull` qil.
- Telegramdan kelgan lavhani (`link` maydoni kanalga olib boradi) qo'lda tuzatma: keyingi yangilanishda o'chib ketadi. Uni kanalning o'zida tuzatish kerak.
- Qo'lda qo'shilgan lavhalar saqlanib qoladi. `site` va `tanlov` bo'limlariga skript tegmaydi.
- Yangi lavha namunasi va `davr` qiymatlari `README.md` da.

## Tekshirish
```
python3 -m json.tool data.json > /dev/null && echo yaxshi
```
JSON buzilsa, sayt ma'lumotni ko'rsata olmaydi.

## Hech qachon
- Parol, API kalit, token yoki o'quvchilarning shaxsiy ma'lumotini faylga yozma: repo ochiq.
- Egasi aniq «ha» demaguncha push, deploy yoki nashr qilma. Avval nima o'zgarganini sodda tilda ayt.

## Muloqot
Egasi dasturchi emas, o'qituvchi. O'zbek tilida (lotin), sodda va qisqa yoz.
