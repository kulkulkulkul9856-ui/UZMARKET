# 🔐 UzMarket - Firebase Xavfsizlik Qoidalari (Security Rules)

Loyiha: `uzmarket-8a8cc`  
Admin: `bmashrapov49@gmail.com`

---

## 1. Cloud Firestore Qoidalari (Firestore Rules)

Firebase Console sahifasida:  
👉 **Build (Сборка) ➔ Firestore Database ➔ Rules (Правила)** bo'limiga kiring va quyidagi kodni qo'ying:

### 🛡️ Xavfsiz va To'liq Qoidalar (Tavsiya etiladi - Ishlab chiqarish va Himoya):

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    
    // Yordamchi funksiyalar
    function isAuthenticated() {
      return request.auth != null;
    }
    
    function isAdmin() {
      return isAuthenticated() && 
        request.auth.token.email.lower() == 'bmashrapov49@gmail.com';
    }

    // 1. Mahsulotlar to'plami (products)
    // - Barcha tashrif buyuruvchilar ko'ra oladi (read)
    // - Faqat Bosh Admin qo'shishi, o'zgartirishi va o'chirishi mumkin (write)
    match /products/{productId} {
      allow read: if true;
      allow write: if isAdmin();
    }

    // 2. Buyurtmalar to'plami (orders)
    // - Xarid qilish: Istalgan mijoz yangi buyurtma qoldirishi mumkin (create)
    // - Barcha buyurtmalarni ko'rish, holatini o'zgartirish: Faqat Bosh Admin
    match /orders/{orderId} {
      allow create: if true;
      allow read, update, delete: if isAdmin();
    }

    // 3. Foydalanuvchilar to'plami (users)
    // - Har bir foydalanuvchi o'z profilini ko'rishi va tahrirlashi mumkin
    // - Admin barcha foydalanuvchilarni ko'ra oladi
    match /users/{userId} {
      allow read, write: if isAuthenticated() && (request.auth.uid == userId || isAdmin());
    }

    // 4. Kategoriyalar to'plami (categories)
    match /categories/{categoryId} {
      allow read: if true;
      allow write: if isAdmin();
    }
  }
}
```

---

### 🧪 Sinov rejimi (Test Mode - Dastlabki sinash uchun eng oson variant):
Agar hali Firebase Auth sozlamagan bo'lsangiz va hamma narsa bemalol yozib o'qilishini xohlasangiz:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if true;
    }
  }
}
```

---

## 2. Firebase Storage Qoidalari (Rasmlar uchun)

👉 **Build ➔ Storage ➔ Rules** bo'limiga kiring:

```javascript
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    
    // Mahsulot rasmlari:
    // - Barcha ko'ra oladi (read)
    // - Faqat admin yuklay oladi (hajmi 5MB gacha bo'lgan rasm)
    match /products/{allPaths=**} {
      allow read: if true;
      allow write: if request.auth != null && 
                      request.auth.token.email.lower() == 'bmashrapov49@gmail.com' &&
                      request.resource.size < 5 * 1024 * 1024 &&
                      request.resource.contentType.matches('image/.*');
    }
    
    // Umumiy qoida
    match /{allPaths=**} {
      allow read: if true;
      allow write: if request.auth != null;
    }
  }
}
```

---

## 3. Google bilan kirishni (Google Sign-In) yoqish

1. Firebase Console-da: **Build ➔ Authentication ➔ Sign-in method** bo'limiga o'ting.
2. **Google** provayderini tanlang va **Enable (Включить)** qiling.
3. Loyiha qo'llab-quvvatlash pochtasiga o'zingizning pochtangizni (`bmashrapov49@gmail.com`) tanlang va **Save** bosing.
4. **Settings ➔ Authorized domains (Авторизованные домены)** bo'limida `localhost` borligiga ishonch hosil qiling.
