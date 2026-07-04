# ☕ Coffee Time — Website Project

A multi-page coffee shop website built with HTML, CSS & Bootstrap 5, themed around the brand logo's warm espresso-to-caramel color palette.

---

## 🎨 Color Palette (from logo)

| Name | Hex | Use |
|---|---|---|
| Espresso | `#21120A` | Nav, dark sections |
| Mahogany | `#4b2d16` | Gradient mid-tone |
| Caramel | `#806040` | Gradient accent |
| Amber | `#c8913a` | Buttons, borders |
| Cream | `#f3e8e8` | Body background |
| Latte | `#e8d5c0` | Section alternates |

---

## 📁 File Structure

```
COFFEE TIME/
├── home.html               ← Homepage
├── aboutus.html            ← About Us
├── coffeeshop.html         ← Full product shop
├── contactus.html          ← Contact form & branches
├── registrationform.html   ← Customer login
│
├── home.css                ← Homepage-specific styles
├── shared.css              ← Nav + Footer shared styles
├── theme.css               ← Unified gradient theme
│
├── img/                    ← General images & logos
└── img(shop)/              ← Product images
```

---

## 🚀 How to Run

### Option 1 — Direct Browser
1. Extract the ZIP
2. Double-click `home.html` — opens in your browser
3. All nav links work relatively (no server needed on same folder)

### Option 2 — VS Code Live Server ✅ (Recommended)
1. Install [VS Code](https://code.visualstudio.com/)
2. Install **Live Server** extension (Ritwick Dey)
3. Open the project folder in VS Code
4. Right-click `home.html` → **Open with Live Server**
5. Opens at `http://127.0.0.1:5500/home.html`

### Option 3 — Python Server
```bash
cd "path/to/COFFEE TIME"
python -m http.server 8080
# Open: http://localhost:8080/home.html
```

---

## 📄 Pages

| Page | File | Content |
|---|---|---|
| Home | `home.html` | Ticker, Navbar, Carousel, Welcome, Categories, News, Testimonials, Parallax, Footer |
| About | `aboutus.html` | Brand story, values, parallax, mission |
| Shop | `coffeeshop.html` | 35+ products: Coffees, Beverages, Cakes, Pastries |
| Contact | `contactus.html` | 6 branch locations, Google Map, Contact form |
| Login | `registrationform.html` | Customer sign-in form |

---

## 🌐 GitHub Upload

### Step 1 — Create Repository
1. Go to [github.com](https://github.com) → New repository
2. Name: `coffee-time-website` | Set Public
3. Click **Create repository**

### Step 2 — Upload Files
**Via website:**
1. Open repo → click **"uploading an existing file"**
2. Drag all files from the project folder
3. Commit message: `Add Coffee Time website`
4. Click **Commit changes**

**Via Git CLI:**
```bash
cd "COFFEE TIME"
git init
git add .
git commit -m "Initial commit - Coffee Time Website"
git remote add origin https://github.com/YOUR_USERNAME/coffee-time-website.git
git branch -M main
git push -u origin main
```

### Step 3 — Enable GitHub Pages (Free Live URL)
1. Repo → **Settings** → **Pages**
2. Source: `main` branch → `/ (root)`
3. Click **Save**
4. Live at: `https://YOUR_USERNAME.github.io/coffee-time-website/home.html`

---

## 👩‍💻 Developer
**Tuba Naeem** — B.S. Software Engineering, Jinnah University for Women, Karachi  
Semester Project — Web Development
