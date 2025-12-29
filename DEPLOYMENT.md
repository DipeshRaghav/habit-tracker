# 🚀 Deployment Guide

This guide will help you deploy your Batman Habit Tracker to GitHub and various hosting platforms.

## 📦 Step 1: Prepare Your Repository

### 1.1 Update package.json
Make sure to update the repository URL in `package.json` with your actual GitHub username and repository name.

### 1.2 Initial Git Setup (if not done)
```bash
git init
git add .
git commit -m "Initial commit: Batman Habit Tracker"
```

## 🔷 Step 2: Create GitHub Repository

### 2.1 Create Repository on GitHub
1. Go to [GitHub](https://github.com) and sign in
2. Click the "+" icon in the top right → "New repository"
3. Repository name: `batman-habit-tracker` (or your preferred name)
4. Description: "A dark-themed habit tracker inspired by Gotham City"
5. Choose **Public** or **Private**
6. **DO NOT** initialize with README, .gitignore, or license (we already have these)
7. Click "Create repository"

### 2.2 Push to GitHub
```bash
# Add your GitHub repository as remote
git remote add origin https://github.com/YOUR_USERNAME/batman-habit-tracker.git

# Rename branch to main (if needed)
git branch -M main

# Add all files
git add .

# Commit
git commit -m "Initial commit: Batman Habit Tracker"

# Push to GitHub
git push -u origin main
```

## 🌐 Step 3: Deploy to Vercel (Recommended - Easiest)

### 3.1 Deploy via Vercel Dashboard
1. Go to [vercel.com](https://vercel.com) and sign in with GitHub
2. Click "Add New Project"
3. Import your `batman-habit-tracker` repository
4. Vercel will auto-detect Vite settings
5. Click "Deploy"
6. Your app will be live in ~2 minutes!

### 3.2 Deploy via Vercel CLI (Alternative)
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel

# Follow the prompts
```

## 🟢 Step 4: Deploy to Netlify

### 4.1 Deploy via Netlify Dashboard
1. Go to [netlify.com](https://netlify.com) and sign in with GitHub
2. Click "Add new site" → "Import an existing project"
3. Select your GitHub repository
4. Build settings (auto-detected):
   - Build command: `npm run build`
   - Publish directory: `dist`
5. Click "Deploy site"
6. Your app will be live!

### 4.2 Deploy via Netlify CLI (Alternative)
```bash
# Install Netlify CLI
npm i -g netlify-cli

# Deploy
netlify deploy --prod
```

## 📄 Step 5: Deploy to GitHub Pages

### 5.1 Install gh-pages
```bash
npm install --save-dev gh-pages
```

### 5.2 Update package.json
Add these scripts:
```json
"scripts": {
  "predeploy": "npm run build",
  "deploy": "gh-pages -d dist"
}
```

### 5.3 Update vite.config.js
```javascript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  base: '/batman-habit-tracker/', // Replace with your repo name
})
```

### 5.4 Deploy
```bash
npm run deploy
```

### 5.5 Enable GitHub Pages
1. Go to your repository on GitHub
2. Settings → Pages
3. Source: Deploy from a branch
4. Branch: `gh-pages` → `/ (root)`
5. Your site will be at: `https://YOUR_USERNAME.github.io/batman-habit-tracker/`

## 🔧 Troubleshooting

### Build Fails
- Make sure all dependencies are installed: `npm install`
- Check Node.js version (should be v16+)
- Review build logs for specific errors

### Routing Issues (404 on refresh)
- Vercel: Already handled automatically
- Netlify: `netlify.toml` redirects are configured
- GitHub Pages: Make sure base path is set in `vite.config.js`

### Environment Variables
- This app doesn't use environment variables, but if you add them:
  - Vercel: Project Settings → Environment Variables
  - Netlify: Site Settings → Environment Variables

## 📝 Post-Deployment

1. Update README.md with your live URL
2. Add badges to README (optional):
   ```markdown
   ![Vercel](https://img.shields.io/badge/Deployed%20on-Vercel-black?logo=vercel)
   ```
3. Share your app! 🎉

## 🎯 Quick Deploy Commands Summary

```bash
# Vercel (Easiest)
npm i -g vercel
vercel

# Netlify
npm i -g netlify-cli
netlify deploy --prod

# GitHub Pages
npm install --save-dev gh-pages
npm run deploy
```

---

**Need help?** Open an issue on GitHub or check the platform's documentation.

