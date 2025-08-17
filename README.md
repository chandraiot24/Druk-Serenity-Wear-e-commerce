# Druk Serenity Wear — Multi‑Page Static Site

A lightweight, mobile‑friendly e‑commerce showcase for Bhutan’s national dress (Gho & Kira).  
Built with **HTML + Tailwind CDN + vanilla JS** — no build step required.

---

## ✨ Features
- Multi‑page: Home, Men, Women, Video Tuition, Reviews, Photo Showcase, Festivals, Shipping, Contact, Order
- Currency switcher (USD / BTN / INR / EUR) — auto‑updates prices
- WhatsApp ordering flow (pre‑filled message)
- Reviews (star ratings + comments) stored in `localStorage`
- Photo Showcase (upload image + caption) stored in `localStorage`
- “This Month’s Star” highlight from the latest photo
- Festival calendar with “Shop the look” links
- Shared header/footer, Bhutan‑inspired visuals
- No backend required — works by opening `index.html`

> **Note on storage**: Reviews and photo uploads are saved per‑device using `localStorage`. They do not sync between visitors unless you add a backend.

---

## 🗂 Project Structure
```
druk-serenity-multipage/
├── index.html          # Home
├── men.html            # Men's Gho catalog + review form
├── women.html          # Women's Kira catalog + review form
├── tuition.html        # How‑to videos (YouTube embeds)
├── reviews.html        # Global reviews hub (filter + search)
├── showcase.html       # Photo posting gallery + monthly star
├── festivals.html      # Festival calendar
├── shipping.html       # Shipping tiers
├── contact.html        # Contact info + form (demo)
├── order.html          # Order form + WhatsApp order link
└── assets/
    ├── app.js         # Shared logic (products, currency, storage, routing)
    ├── styles.css     # Shared styles
    └── logo.png       # Brand logo (replace with your final logo)
```

---

## 🚀 Getting Started (Local)
1. **Download & unzip** the project folder.
2. Double‑click `index.html` to open in your browser.
3. (Optional) Use VS Code **Live Server** for a better dev experience.

---

## 🛠 Customization
Open `assets/app.js` and update these sections:

### Phone / WhatsApp
```js
const PHONE = "97517990248";
```

### Currency & Rates
```js
const FX = { USD:1, BTN:83, INR:83, EUR:0.92 };
```

### Products
- **Men’s**: `PRODUCTS_MEN`
- **Women’s**: `PRODUCTS_WOMEN`

Each product:
```js
{ id:'men-gho', name:'Gho (Men)', desc:'...', priceUSD:169, img:'assets/your-photo.jpg' }
```
> Replace the `img:` with your **real photo path** in `/assets`. PNG or JPG works best.

### Replace the Logo
- Put your final logo as `assets/logo.png` (same filename).  
- If you want the background removed, ask and I’ll deliver a cleaned version.

### Reviews & Photos (Demo)
- Stored in the browser via `localStorage` keys: `dsw_reviews`, `dsw_photos`.
- To clear during testing: open DevTools Console and run:
  ```js
  localStorage.removeItem('dsw_reviews'); localStorage.removeItem('dsw_photos');
  ```

---

## 💳 Payments (No‑Backend Option)
- Create **Stripe Payment Links** (or any gateway links).  
- In `app.js`, edit the `productCard(...)` HTML to replace the “Buy Now” link:
  ```js
  <a href="https://buy.stripe.com/..." class="...">Buy Now</a>
  ```
- Keep the **WhatsApp** CTA as a backup chat channel.

---

## 🌐 Deployment
### Netlify (easiest)
1. Go to https://app.netlify.com → **Add new site** → **Deploy manually**.
2. Drag the whole unzipped folder.  
3. Copy the generated site URL (e.g., `https://…netlify.app`).  
4. **Custom domain**: Site Settings → Domain → Add custom domain.

### GitHub Pages
1. New repo → upload all files.  
2. **Settings → Pages** → Source: *Deploy from a branch* → `main` → `/ (root)`.  
3. Wait for Pages to publish.

### cPanel / Shared Hosting
1. Upload files to `public_html/`.  
2. Ensure `index.html` is at the root.

---

## 🔒 Privacy
- This demo stores user reviews & photos **locally** on the visitor’s device (`localStorage`).  
- For production with multi‑user data, add a proper backend (I can help you set up a simple API + storage).

---

## 🧪 Smoke Test Checklist
- Header links navigate to all pages ✔
- Currency selector updates prices on Home, Men, Women, Shipping, Order ✔
- “Buy Now” opens `order.html` with product pre‑filled ✔
- WhatsApp buttons open pre‑filled chat ✔
- Add a review on Men/Women; verify on Reviews page ✔
- Upload a photo; verify it appears in Showcase and as “This Month’s Star” ✔

---

## 📄 License / Usage
© 2025 **Druk Serenity Wear**. All rights reserved.  
This template may be used for Druk Serenity Wear and its marketing channels.  
Please do not redistribute brand assets (logo, product photos) without permission.

---

## 🤝 Credits
- UI design & code authored for Druk Serenity Wear (Bhutan).  
- Tailwind CSS CDN for utility classes.  
- YouTube videos embedded for dressing tuition (attribution to original creators).

---

## ❓Need Help?
- WhatsApp: +975 17990248
- Or ask here — I can add your real photos, clean the logo background, wire Stripe, or translate to Dzongkha.
