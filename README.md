# 🚀 NETXYE WEBSITE — CLIENT DELIVERY PACKAGE
**Prepared for:** Netxye Automation  
**Date:** May 26, 2026  
**Delivery Type:** Full Website Source Code + Assets

---

## 📦 WHAT'S INSIDE THIS PACKAGE

```
Netxye-Client-Delivery/
│
├── README.md                        ← You are here (read this first)
│
├── code/
│   └── NetxyeWebsite-FINAL.jsx      ← Complete website source code (React)
│
└── assets/
    ├── logo-original.png            ← Original Netxye logo (with background)
    └── logo-transparent.png         ← Netxye logo (background removed, for web use)
```

---

## 🌐 WEBSITE OVERVIEW

| Property        | Details                                      |
|----------------|----------------------------------------------|
| **Framework**  | React (JSX — single file, zero dependencies) |
| **Pages**      | 1-page scrollable website                    |
| **Sections**   | Home · Services · About Us · Contact         |
| **Theme**      | Dark navy/blue with gold (#ffb400) accents   |
| **Fonts**      | Google Fonts — Poppins (300–800 weight)      |
| **Responsive** | Mobile · Tablet · Desktop — fully adaptive  |

---

## ✅ FEATURES INCLUDED

### 🔷 Navbar
- Animated full-screen overlay menu
- Menu items: **Home · Services · About Us · Contact Us · Get Leads 🚀**
- **Get Leads 🚀** button scrolls directly to the "Get Your Free Consultation" form and auto-focuses the first field
- Active section highlighting as user scrolls
- Logo: Netxye blue/purple N logo (transparent background)

### 🔷 Hero Section
- Auto-sliding background image carousel (with touch swipe support)
- **"Get Your Free Consultation"** form with:
  - Full Name
  - Phone Number
  - Email Address
  - Project Details
  - Sends email directly to **netxye@gmail.com** via EmailJS

### 🔷 Services Section
- Animated stat counters (Projects, Leads, ROI, Cities)
- Service cards with hover effects

### 🔷 About Us Section
- Company story and highlights

### 🔷 Contact Section
- **"Send Us a Message"** form — sends to **netxye@gmail.com**
- Thank You modal confirmation after submission

### 🔷 Footer
- Quick Links · Company Links · Contact Info
- **Email:** [netxye@gmail.com](mailto:netxye@gmail.com) → clicking opens Gmail/mail app
- **Phone:** +91 91297 07834 → clicking opens phone dialer (mobile) or calling app (PC)
- Social media: Facebook · Instagram · YouTube

---

## 📧 EMAIL CONFIGURATION (EmailJS)

The website uses **EmailJS** to send form submissions directly to your inbox — no backend server needed.

| Setting         | Value                          |
|----------------|-------------------------------|
| **To Email**   | netxye@gmail.com              |
| **Service**    | EmailJS (free tier available) |
| **Forms**      | Hero form + Contact form       |

> ⚠️ **Important:** If emails stop working, log in to [emailjs.com](https://emailjs.com) and check your service/template IDs are active.

---

## 📱 SOCIAL MEDIA LINKS (currently configured)

| Platform    | URL                                                          |
|------------|--------------------------------------------------------------|
| Facebook   | https://www.facebook.com/profile.php?id=61576395373106       |
| Instagram  | https://www.instagram.com/netxye/                            |
| YouTube    | https://youtube.com/@netxye                                  |

---

## 🛠️ HOW TO USE / DEPLOY

### Option 1 — Use on any React project
1. Copy `NetxyeWebsite-FINAL.jsx` into your React project's `/src` folder
2. Import it in `App.jsx`:
   ```jsx
   import NetxyeWebsite from './NetxyeWebsite-FINAL';
   export default function App() { return <NetxyeWebsite />; }
   ```
3. Run `npm install && npm start`

### Option 2 — Deploy to Vercel (free, recommended)
1. Create a new React app: `npx create-react-app netxye`
2. Replace `src/App.js` content with the import above
3. Copy the JSX file into `src/`
4. Push to GitHub → connect to [vercel.com](https://vercel.com) → deploy in 1 click

### Option 3 — Deploy to Netlify (free)
Same as Vercel — connect your GitHub repo to [netlify.com](https://netlify.com)

---

## 🎨 BRAND ASSETS

| Asset                     | File                        | Usage                          |
|--------------------------|-----------------------------|-------------------------------|
| Logo (transparent)       | `logo-transparent.png`      | Website, presentations, docs  |
| Logo (original w/ black) | `logo-original.png`         | Dark backgrounds, print        |

**Brand Colors:**
- Primary Dark: `#060d20` (navy black)
- Accent Gold: `#ffb400`
- Blue Gradient: `#1f3c88` → `#00c6ff`
- Purple/Pink: `#7b2ff7` → `#f107a3`

---

## 📞 CONTACT & SUPPORT

If you need any changes to the website:
- **Email:** netxye@gmail.com
- **Phone:** +91 91297 07834

---

## 📋 CHANGE LOG (Session Summary)

| # | Change Made |
|---|-------------|
| 1 | Footer email linked to Gmail (`mailto:`) |
| 2 | Footer phone linked to dialer (`tel:`) |
| 3 | Logo updated to new blue/purple N design |
| 4 | Logo background removed (transparent PNG) |
| 5 | Logo size increased, fits properly in navbar |
| 6 | **Contact Us** added to fullscreen menu |
| 7 | **Get Leads 🚀** button connected to "Get Your Free Consultation" form |

---

*© 2026 Netxye Automation. All rights reserved.*
