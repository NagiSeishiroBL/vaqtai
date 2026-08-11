# VaqtAI Complete PWA

Bu paket VaqtAI'ning mobile-first, adaptive AI coach prototipidir.

## Funksiyalar
- AI Coach bilan tabiiy chat
- Chatdan qiziqish, vaqt va energiya signallarini ajratish
- AI Memory / foydalanuvchi profili
- Bo‘sh vaqt so‘rovi
- Profilga mos vazifalarni ranking qilish
- Bir nechta vazifa varianti
- XP, level, streak, 7 kunlik grafik, achievements
- Bajarilgan/rad etilgan vazifalardan keyingi rankingni o‘zgartirish
- Web Speech motivatsiya
- Notification permission
- PWA manifest va Service Worker
- LocalStorage orqali progress va xotira

## Haqiqiy LLM ulash
Hozirgi AI chat frontenddagi adaptive prototip. Haqiqiy ChatGPT darajasidagi AI uchun API keyni frontendga qo‘ymasdan backend kerak:

PWA -> Spring Boot backend -> LLM API -> MySQL/PostgreSQL -> Web Push

Backendda foydalanuvchi profili, conversation summary, task history va preferences saqlanadi.

## Telefon
PWA install qilish uchun HTTPS hosting kerak. `file://` yoki `content://` orqali ochilganda Service Worker/PWA install ishlamasligi mumkin.
