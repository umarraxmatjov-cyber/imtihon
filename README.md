# Xarajatlarni boshqarish tizimi

Muallif: umar rahmatjonov

Next.js (App Router) + TypeScript bilan yozilgan Expense Management System.
Ma’lumotlar data/expenses.ts ichidagi massivda saqlanadi (database yo’q).

## Imkoniyatlar
- CRUD: yaratish, ro’yxat, detail, tahrirlash (PATCH), o’chirish
- API: GET/POST /api/expenses, GET/PATCH/DELETE /api/expenses/[id]
- Qidiruv, kategoriya va min/max summa filtri
- Saralash: amount va date bo’yicha
- Pagination: har sahifada 5 ta, query parametrlar URLda saqlanadi
- Bonus: responsive dizayn, loading.tsx, not-found.tsx, form validation

## Sahifalar
- / bosh sahifa
- /expenses ro’yxat
- /expenses/add yangi xarajat
- /expenses/[id] detail
- /expenses/edit/[id] tahrirlash

## Local ishga tushirish
npm install
npm run dev
So’ng http://localhost:3000 ni oching.

## Live URL
https://SIZNING-LOYIHANGIZ.vercel.app

## Eslatma
Ma’lumot xotirada saqlanadi, server qayta ishga tushganda boshlang’ich holatga qaytadi.