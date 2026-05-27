# Prem's 30-Day SQL Boot Camp

A fully self-contained, static web application for learning SQL, IT Support, Python basics, and European tech job preparation.

## 🚀 Live Demo
Once deployed, your site will be at:
`https://YOUR-USERNAME.github.io/sql-training-dashboard/`

## 📁 Project Structure
```
sql-training-dashboard/
├── index.html        ← The entire app (single file)
├── .nojekyll         ← Tells GitHub Pages: NO Jekyll processing
└── README.md         ← This file
```

## ✅ How to Deploy on GitHub Pages

### Step 1 — Upload to GitHub
1. Go to [github.com](https://github.com) and log in
2. Click **"New repository"**
3. Name it: `sql-training-dashboard`
4. Set visibility to **Public**
5. Click **"Create repository"**
6. Upload all 3 files: `index.html`, `.nojekyll`, `README.md`

### Step 2 — Enable GitHub Pages
1. Go to your repository → **Settings**
2. Click **Pages** in the left sidebar
3. Under **Source**, select **"Deploy from a branch"**
4. Branch: `main` | Folder: `/ (root)`
5. Click **Save**
6. Wait 1–2 minutes
7. Visit: `https://YOUR-USERNAME.github.io/sql-training-dashboard/`

## ❌ Why It Was Failing Before
The repository had a GitHub Actions workflow configured to build with **Jekyll** (a Ruby-based static site generator). This project is a pure HTML/CSS/JS file — it doesn't need Jekyll at all. Jekyll was trying to process `assets/css/style.scss` which didn't exist.

**Fix applied:** Added `.nojekyll` file → GitHub Pages now serves files directly without any build process.

## 🛠️ Tech Stack
- Pure HTML5
- Inline CSS (no external stylesheets)
- Vanilla JavaScript
- Google Fonts (loaded from CDN)
- No build tools, no npm, no Ruby, no Jekyll

## 📋 Features
- 30-day interactive SQL training curriculum
- Mock company environment (NordTech Solutions)
- Day-by-day lessons with SQL syntax highlighting
- Practice tasks with reveal-on-demand answers
- ITIL concepts and IT Support interview prep
- Python basics section
- Progress tracking via localStorage
- Fully responsive design
