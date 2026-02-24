# 🛍️ Petty Shop — Admin Dashboard

Hyper-local grocery e-commerce admin panel built with **React + Vite**.

## 🚀 Deploy for FREE in 5 Minutes

### Option A — Vercel (Recommended)

1. **Create a GitHub repo**
   - Go to [github.com/new](https://github.com/new)
   - Name it `pettyshop-dashboard`, click **Create repository**

2. **Upload your files**
   ```bash
   # In your terminal, inside the pettyshop folder:
   git init
   git add .
   git commit -m "Initial commit - Petty Shop Dashboard"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/pettyshop-dashboard.git
   git push -u origin main
   ```

3. **Deploy on Vercel**
   - Go to [vercel.com](https://vercel.com) → Sign up free with GitHub
   - Click **"Add New Project"**
   - Select your `pettyshop-dashboard` repo
   - Vercel auto-detects Vite — click **Deploy**
   - ✅ Your site is live at `https://pettyshop-dashboard.vercel.app`

---

### Option B — Netlify (Drag & Drop — No GitHub needed!)

1. **Build the project locally**
   ```bash
   npm install
   npm run build
   ```
   This creates a `dist/` folder.

2. **Deploy instantly**
   - Go to [app.netlify.com/drop](https://app.netlify.com/drop)
   - **Drag and drop the `dist/` folder** into the browser
   - ✅ You get a live URL like `https://random-name-123.netlify.app` instantly!

3. **Optional: Custom domain**
   - In Netlify dashboard → Domain settings → Add custom domain (free with Netlify subdomain)

---

### Option C — GitHub Pages (Free with GitHub account)

1. Install the gh-pages package:
   ```bash
   npm install --save-dev gh-pages
   ```

2. Add to `package.json` scripts:
   ```json
   "predeploy": "npm run build",
   "deploy": "gh-pages -d dist"
   ```

3. Add to `vite.config.js`:
   ```js
   base: '/pettyshop-dashboard/',
   ```

4. Run:
   ```bash
   npm run deploy
   ```
   ✅ Live at `https://YOUR_USERNAME.github.io/pettyshop-dashboard`

---

## 💻 Run Locally

```bash
npm install
npm run dev
# Open http://localhost:5173
```

## 🏗️ Tech Stack

- **React 18** — UI framework
- **Vite** — Build tool (fast HMR)
- **Inline styles** — Zero CSS dependencies

## ✨ Features

- 📦 Order Management with Approve/Reject/Dispatch/Deliver workflow
- 🛒 Online Order placement with 4-step checkout
- 👥 Customer Management with creation form
- 🛍️ Product Catalog with full CRUD
- 📍 4km Geofence validation
- 💳 Online & COD payment simulation
- 🗄️ MongoDB schema viewer
- 🏗️ System architecture reference
