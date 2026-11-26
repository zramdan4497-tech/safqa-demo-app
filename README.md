# صفقة (Safqa)
Broker marketplace: cars, real estate, rentals. (c) 2026 Ziad Alaa. All rights reserved.
Run: `node --no-warnings server.js` (Node >= 22.5, no npm install needed), open http://localhost:3000
Env: PORT, DB (sqlite file path). Data in safqa.db.
PWA: manifest + service worker + icons. Needs HTTPS when hosted to be installable (localhost works).
Photos: up to 6 per listing, JPEG only, compressed in browser to max 1280px (<=700KB), stored in uploads/ next to the DB (keep that folder when deploying).
Env: ADMIN_EMAIL + ADMIN_PASSWORD create the admin account at startup (admin who approves payment requests); public signup can never take the admin email. PAY_INFO: text shown to users with your payment details. Without ADMIN_EMAIL there is no admin.
