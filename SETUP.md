# Instalarea ExamCrafter

Ai nevoie de Node.js și de un proiect [Firebase](https://console.firebase.google.com).

## 1. Aplicația

```bash
git clone https://github.com/alexmihalascu/ExamCrafter.git
cd ExamCrafter
npm install
cp .env.example .env
```

## 2. Firebase

1. În **Authentication > Sign-in method**, activează **Google**. Aplicația nu folosește autentificarea cu email și parolă.
2. În **Firestore Database**, creează o bază de date în modul **Production**.
3. În **Storage**, creează un bucket. Aici se salvează avatarele.
4. În **Project settings > Your apps**, înregistrează o aplicație web și copiază valorile în `.env`.

Fișierul `.env` este ignorat de git. În producție, setează aceleași variabile în platforma de hosting, apoi adaugă domeniul în **Authentication > Settings > Authorized domains**.

## 3. Reguli de securitate

Copiază [`firestore.rules`](firestore.rules) în **Firestore Database > Rules** și [`storage.rules`](storage.rules) în **Storage > Rules**, apoi publică-le.

Dacă ai folosit regulile din versiunile mai vechi ale acestui ghid, înlocuiește-le. Ele permiteau oricărui utilizator să își schimbe câmpul `role` în `admin`.

## 4. Pornire

```bash
npm run dev      # http://localhost:5173
npm run build    # build de producție în dist/
```

## 5. Primul set de întrebări

După autentificare, deschide pagina seturilor de întrebări și creează un set. Poți adăuga întrebări manual sau le poți importa din JSON, CSV ori Excel. Aplicația oferă câte un model pentru fiecare format.

## Probleme frecvente

- **`auth/configuration-not-found`**: verifică valorile din `.env`, apoi repornește serverul de development.
- **`auth/unauthorized-domain`**: adaugă domeniul în **Authorized domains**.
- **`Missing or insufficient permissions`**: verifică dacă regulile de la pasul 3 sunt publicate.
