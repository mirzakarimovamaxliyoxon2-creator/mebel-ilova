<<<<<<< HEAD
# 📱 Mebel Saroyi - Telefon ilovasiga aylantirish

Bu qo'llanma sizga ilovani **PWA (Progressive Web App)** sifatida telefon ilovasiga aylantirish bo'yicha **boshidan oxirigacha** ko'rsatadi.

## ✅ Nima olasiz?

- Telefon ekranida ikonkasi bo'lgan haqiqiy ilova
- Internet bo'lmaganda ham ishlaydi (offline)
- Google Play / App Store kerak emas
- **To'liq bepul**
- Yangilanish avtomatik

---

## 🎯 1-QADAM: Kompyuterga Node.js o'rnatish

1. **nodejs.org** saytiga kiring
2. **LTS** versiyasini yuklab oling (yashil tugma)
3. O'rnatib qo'ying (faqat **Next, Next, Install**)
4. Tekshirish: kompyuterda **Terminal** (yoki **Command Prompt**) oching va yozing:
   ```
   node --version
   ```
   Agar `v20.x.x` ko'rinsa - to'g'ri o'rnatilgan ✓

---

## 🎯 2-QADAM: Loyiha papkasini tayyorlash

1. Kompyuterda yangi papka yarating, masalan: `mebel-saroyi`
2. Men yuborgan **barcha fayllarni** shu papkaga ko'chiring (struktura quyida)
3. Terminal'ni shu papkada oching:
   - **Windows**: papkada Shift + o'ng tugma → "Open PowerShell here"
   - **Mac**: papkada o'ng tugma → "New Terminal at Folder"

### Papka strukturasi shunday bo'lishi kerak:
```
mebel-saroyi/
├── package.json
├── vite.config.js
├── index.html
├── public/
│   ├── favicon.svg
│   ├── icon-192.png
│   └── icon-512.png
└── src/
    ├── main.jsx
    ├── App.jsx
    └── index.css
```

---

## 🎯 3-QADAM: Loyihani ishga tushirish

Terminalda quyidagi buyruqlarni **ketma-ket** yozing:

```bash
npm install
```
*(2-3 daqiqa kutiladi - barcha kerakli kutubxonalarni yuklaydi)*

```bash
npm run dev
```
*(ilovani ishga tushiradi)*

Endi brauzerda **http://localhost:5173** ni oching - ilovangizni ko'rasiz! 🎉

---

## 🎯 4-QADAM: Internetga joylashtirish (PWA bo'lishi uchun zarur)

PWA telefon ilovasi bo'lib ishlashi uchun saytning **HTTPS** orqali internetda joylashishi kerak.

### Eng oson yo'l - Vercel (bepul):

1. **github.com** da akkaunt oching
2. Yangi "repository" yarating: nomi `mebel-saroyi`
3. Loyihani GitHub'ga yuklang:
   ```bash
   git init
   git add .
   git commit -m "Mebel saroyi"
   git remote add origin https://github.com/SIZNING-USERNAME/mebel-saroyi.git
   git push -u origin main
   ```
4. **vercel.com** ga kiring (GitHub bilan ro'yxatdan o'ting)
5. "Add New Project" → GitHub repositoryni tanlang → "Deploy"
6. **2 daqiqadan keyin** sizda havola bo'ladi: `mebel-saroyi.vercel.app`

---

## 🎯 5-QADAM: Telefonga ilova sifatida o'rnatish

### Android telefonda:
1. **Chrome** brauzerida saytingizni oching (masalan: `mebel-saroyi.vercel.app`)
2. Yuqori o'ng burchakdagi **uch nuqta** menyusini bosing
3. **"Bosh ekranga qo'shish"** yoki **"Ilovani o'rnatish"** ni tanlang
4. **"O'rnatish"** ni bosing

✅ Telefon ekranida **Mebel Saroyi** ikonkasi paydo bo'ladi - haqiqiy ilova kabi!

### iPhone (iOS) da:
1. **Safari** brauzerida saytingizni oching
2. Pastdagi **ulashish (share)** tugmasini bosing (kvadrat va o'q)
3. **"Add to Home Screen"** ni tanlang
4. **"Add"** ni bosing

---

## 🎯 6-QADAM: Telegram botni ulash

Sotuvchi paneliga **parol** bilan kiring (boshlang'ich: `admin123`), keyin:

1. **Telegram'da @BotFather** ga yozing
2. `/newbot` buyrug'ini yuboring → bot nomini bering → username bering
3. **Bot tokenini** nusxalang (masalan: `7234567890:AAEhBOweik6...`)
4. O'z botingizga "Salom" deb yozing
5. **@userinfobot** ga `/start` yuboring → **Chat ID** ni oling
6. Ilovada: **Sotuvchi paneli → Sozlamalar → Telegram**
7. Token va Chat ID ni kiriting → **"Test yuborish"** tugmasini bosing

Endi har bir buyurtma Telegramga avtomatik keladi! 📲

---

## 🔧 Muammolar bo'lsa

**"npm install" xato bersa:**
- Internet aloqasi borligini tekshiring
- Node.js to'g'ri o'rnatilganini tekshiring

**Sayt ochilmasa:**
- Terminalni yopmang (ilova ishlab turishi kerak)
- Brauzerda http://localhost:5173 manzilini aniq yozing

**"Ilovani o'rnatish" tugmasi ko'rinmasa:**
- Sayt **HTTPS** orqali ochilganmi tekshiring (Vercel'da avtomatik)
- Chrome'ning yangi versiyasini ishlatayotganingizni tekshiring

---

## 📞 Keyingi qadamlar

Agar bironta qiyinchilik bo'lsa, menga aytib bering - qaysi qadamda muammo bo'lganini, men ko'rsatib boraman.

Boshqa qo'shimcha imkoniyatlar ham qo'shish mumkin:
- 💳 Onlayn to'lov (Click, Payme)
- 📸 Mahsulot rasmlari yuklash
- 👥 Ko'p sotuvchi tizimi
- 📊 Buyurtmalar tarixi
- 🌍 Rus tiliga tarjima

**Omad!** 🚀
=======
# mebel-ilova
>>>>>>> 859ce1d424ce8dfecebd9b2e388a26274f5966a1
