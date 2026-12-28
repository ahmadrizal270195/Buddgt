# Buddgt — GitHub + Firebase + Vercel

## 1. Firebase
1. console.firebase.google.com > Add project.
2. Authentication > Sign-in method > aktifkan Google.
3. Firestore Database > Create (production mode, region asia-southeast2).
4. Tab Rules: tempel isi `firestore.rules` > Publish.
5. Project settings > Your apps > Web (</>): salin nilai apiKey, authDomain, projectId, appId ke `firebase-config.js` (menempel seluruh potongan kode dari Firebase juga bisa).

## 2. GitHub
Buat repository, lalu Add file > Upload files (semua file di folder ini) > Commit.

## 3. Vercel
vercel.com > Add New > Project > Import repo. Framework: Other, tanpa build command > Deploy.

## 4. Sambungkan
Firebase > Authentication > Settings > Authorized domains > tambahkan domain Vercel (xxx.vercel.app).

## Urutan pakai
Buat dompet, lalu kategori + anggaran, baru catat transaksi.
