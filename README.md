# 💬 ChatKu – Frontend (Netlify)

Frontend ChatKu yang di-deploy ke Netlify, terhubung ke backend Railway.

---

## 🔧 Sebelum Deploy – Edit URL Backend

Buka `index.html`, cari baris ini (sekitar baris 266):

```js
const BACKEND = ...
  : 'GANTI_DENGAN_URL_RAILWAY';   // ← EDIT INI
```

Ganti `GANTI_DENGAN_URL_RAILWAY` dengan URL Railway backend kamu, contoh:
```js
  : 'https://chatku-server-production.up.railway.app';
```

---

## 🚀 Cara Deploy ke Netlify via GitHub

### Langkah 1 – Push ke GitHub
```bash
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/username/chatku-frontend.git
git push -u origin main
```

### Langkah 2 – Hubungkan ke Netlify
1. Buka https://netlify.com → Login
2. Klik **"Add new site"** → **"Import an existing project"**
3. Pilih **GitHub** → pilih repo `chatku-frontend`
4. Build settings:
   - **Branch**: `main`
   - **Build command**: *(kosongkan)*
   - **Publish directory**: `.`
5. Klik **"Deploy site"**

Netlify otomatis deploy setiap kali kamu `git push`! 🎉
