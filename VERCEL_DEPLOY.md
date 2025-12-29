# 🚀 Deploy to Vercel - Quick Guide

## Method 1: Deploy via Vercel Dashboard (Easiest)

### Step 1: Push Your Code to GitHub
Make sure your code is pushed to GitHub:
```bash
git add .
git commit -m "Ready for deployment"
git push
```

### Step 2: Go to Vercel
1. Visit [vercel.com](https://vercel.com)
2. Sign in with your **GitHub account** (recommended)

### Step 3: Import Your Project
1. Click **"Add New Project"** button
2. Find and select your `batman-habit-tracker` repository
3. Click **"Import"**

### Step 4: Configure Build Settings
Vercel will auto-detect Vite, but verify these settings:
- **Framework Preset:** Vite (should be auto-detected)
- **Build Command:** `npm run build` (default)
- **Output Directory:** `dist` (default)
- **Install Command:** `npm install` (default)

### Step 5: Deploy!
1. Click **"Deploy"** button
2. Wait 1-2 minutes for the build to complete
3. Your app will be live! 🎉

### Step 6: Get Your Live URL
- Vercel will provide a URL like: `https://batman-habit-tracker.vercel.app`
- You can customize the domain in project settings

---

## Method 2: Deploy via Vercel CLI

### Step 1: Install Vercel CLI
```bash
npm install -g vercel
```

### Step 2: Login to Vercel
```bash
vercel login
```

### Step 3: Deploy
From your project directory:
```bash
vercel
```

### Step 4: Follow Prompts
- Link to existing project? **No** (first time)
- Set up and deploy? **Yes**
- Which scope? Choose your account
- Link to existing project? **No**
- Project name: `batman-habit-tracker` (or your choice)
- Directory: `./` (current directory)
- Override settings? **No**

### Step 5: Production Deploy
For production deployment:
```bash
vercel --prod
```

---

## ✅ Post-Deployment Checklist

1. **Test Your Live Site**
   - Visit the provided URL
   - Test adding habits
   - Test marking completions
   - Refresh page to verify data persistence

2. **Custom Domain (Optional)**
   - Go to Project Settings → Domains
   - Add your custom domain

3. **Environment Variables (Not needed for this app)**
   - This app doesn't use environment variables
   - If you add them later, set them in Project Settings

4. **Automatic Deployments**
   - Every push to `main` branch = automatic deployment
   - Preview deployments for pull requests

---

## 🔧 Troubleshooting

### Build Fails?
- Check build logs in Vercel dashboard
- Ensure `package.json` has correct build script
- Verify Node.js version (Vercel uses latest LTS)

### App Works Locally But Not on Vercel?
- Check browser console for errors
- Verify all files are committed to GitHub
- Check that `dist` folder is in `.gitignore` (it should be)

### Data Not Persisting?
- This is normal! localStorage is browser-specific
- Each user's data is stored in their browser
- This is expected behavior for client-side storage

---

## 📝 Notes

- **Free Tier:** Vercel offers generous free tier
- **Auto-Deploy:** Every git push = new deployment
- **Preview URLs:** Get preview URLs for every commit
- **Analytics:** Available in Vercel dashboard

---

**That's it! Your Batman Habit Tracker will be live in minutes! 🦇**

