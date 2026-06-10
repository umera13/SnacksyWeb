# SnacksyWeb

Snacksy is a premium, fully responsive food and beverage catalog landing page built using modern semantic HTML5 and vanilla CSS. The design system is inspired by the signature Starbucks aesthetic: deep forest green tones, warm cream surfaces, and full-pill interactive components. 

The catalog features **24 distinct products** complete with unique image assets and localized pricing in **Indian Rupees (₹)**.

---

## 🚀 Live Preview & Quick Start

Since this is a fully static project (vanilla HTML5 and CSS3), no compilation or complex build step is required. 

### Local Run
1. Navigate into the project directory: `C:\HTML_TAP\SnacksyWeb`.
2. Double-click the **[index.html](index.html)** file to open it directly in any web browser.
3. Or, spin up a local development server (e.g. using VS Code **Live Server** or Python):
   ```bash
   # Python 3
   python -m http.server 8000
   ```

---

## 🌟 Key Features

* **24 Unique Product Cards:** Spreads across 4 categorized sections:
  * ☕ **Hot Drinks** (Lattes, Cappuccinos, Macchiatos)
  * 🧊 **Iced Drinks** (Cold Brews, Shaken Espressos, Frappuccinos)
  * 🥐 **Bakery & Sweets** (Butter Croissants, Cinnamon Rolls, Red Velvet)
  * 🥪 **Savory Eats** (Sous-vide Egg Bites, Spinach Wraps, Paninis)
* **24 Unique Images:** Each card points to its own high-quality, local image downloaded from Unsplash (`images/product1.jpg` to `images/product24.jpg`).
* **Starbucks Design Token Compliance:**
  * **Forest Palette:** Primary Green (`#1E3932`), Secondary Green-Grey (`#6F7E72`), Tertiary Accent (`#006241`), and Neutral Canvas (`#F2F0EB`).
  * **Full-Pill Borders:** All buttons, tags, and inputs use a `100px` border-radius. Product cards feature an organic, bubbly `48px` border-radius.
  * **Accent Limitation Rule:** The Tertiary Accent Green (`#006241`) is strictly reserved for exactly **one major action button per viewport** (the Hero "Order Now" button and the Footer "Subscribe" button). All catalog cards utilize outline buttons.
* **Sticky Category Filter Bar:** Fixed category navigation stuck below the header for fast anchor jumps to menu sections.
* **Active Category Spy:** Lightweight JavaScript scroll listener that dynamically highlights the category button corresponding to the section currently in view.
* **Responsive Layout:** Adaptive styling using CSS Grid and Flexbox that transitions down to single columns for a seamless reading experience on mobile devices.

---

## 📁 File Structure

```text
C:\HTML_TAP\SnacksyWeb\
├── index.html        # Semantic HTML5 markup, product catalog, and ScrollSpy script
├── style.css         # Custom stylesheet defining design tokens, layouts, and animations
├── README.md         # Deployment & documentation guide
└── images/           # Curated high-resolution local images
    ├── hero.jpg      # Matcha latte art (Hero header image)
    ├── product1.jpg  # Caffe Latte
    ├── product2.jpg  # Cappuccino
    ...
    └── product24.jpg # Ham & Swiss Croissant
```

---

## ☁️ Deployment Instructions

You can host and deploy this static website for free in under a minute using any of the following platforms:

### 1. Netlify (Drag & Drop - Easiest)
1. Go to [Netlify Drop](https://app.netlify.com/drop).
2. Drag and drop the entire `SnacksyWeb` folder into the upload box.
3. Your site is live! Netlify will instantly provide a public link.

### 2. Vercel (CLI or GitHub)
If you use GitHub:
1. Initialize a git repository inside the folder, commit the code, and push to GitHub.
2. Link your repository on [Vercel Dashboard](https://vercel.com).
3. Set the build commands to **none** (leave defaults for static HTML) and deploy.

### 3. GitHub Pages
1. Push the folder to a public GitHub repository.
2. Go to repository **Settings** -> **Pages**.
3. Under *Build and deployment*, set the source to deploy from the **main** branch (root folder) and click save.
4. Your site will be live at `https://<your-username>.github.io/<repo-name>/` in a few moments.
