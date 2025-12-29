# 🦇 Quick GitHub Setup Guide

Follow these steps to push your code to GitHub and deploy:

## Step 1: Create GitHub Repository

1. Go to https://github.com/new
2. Repository name: `batman-habit-tracker` (or your choice)
3. Description: "A dark-themed habit tracker inspired by Gotham City"
4. Choose **Public** or **Private**
5. **DO NOT** check "Add a README file" (we already have one)
6. Click **"Create repository"**

## Step 2: Update package.json

Open `package.json` and replace `yourusername` with your actual GitHub username:
```json
"repository": {
  "type": "git",
  "url": "https://github.com/YOUR_USERNAME/batman-habit-tracker.git"
}
```

Also update the `author` field with your name.

## Step 3: Push to GitHub

Run these commands in your terminal (in the project directory):

```bash
# Add all files
git add .

# Create initial commit
git commit -m "Initial commit: Batman Habit Tracker"

# Rename branch to main (if needed)
git branch -M main

# Add your GitHub repository (replace YOUR_USERNAME)
git remote add origin https://github.com/YOUR_USERNAME/batman-habit-tracker.git

# Push to GitHub
git push -u origin main
```

## Step 4: Deploy (Choose One)

### Option A: Vercel (Easiest - Recommended)
1. Go to https://vercel.com
2. Sign in with GitHub
3. Click "Add New Project"
4. Import your repository
5. Click "Deploy" - Done! 🎉

### Option B: Netlify
1. Go to https://netlify.com
2. Sign in with GitHub
3. "Add new site" → "Import an existing project"
4. Select your repository
5. Click "Deploy site" - Done! 🎉

## That's It!

Your app will be live in minutes. Check `DEPLOYMENT.md` for detailed instructions.

