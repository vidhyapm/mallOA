# GitHub & Vercel Setup Guide

## Quick Start: Push to GitHub

### 1. Initialize Git Repository (if not done)
```bash
cd c:\Projects\America
git init
git config user.name "Your Name"
git config user.email "your@email.com"
```

### 2. Create .gitignore (Optimized for Vercel)
```
node_modules/
.venv/
__pycache__/
.DS_Store
.env
.env.local
```

### 3. Add Files to Git
```bash
# Add everything except media files
git add index.html css/ js/ DEPLOYMENT.md OPTIMIZATION_REPORT.md .gitignore

# Optional: Add images/videos if using GitHub (not recommended for 48MB+)
# git add images/ public/video/

git commit -m "Initial commit: Mall of America presentation"
```

### 4. Create GitHub Repository
- Go to https://github.com/new
- Name: `mall-of-america-presentation`
- Description: "Interactive Mall of America floor map presentation with Digideck"
- Public/Private: Choose based on preference
- Click "Create repository"

### 5. Push to GitHub
```bash
git remote add origin https://github.com/YOUR_USERNAME/mall-of-america-presentation.git
git branch -M main
git push -u origin main
```

## Deploy to Vercel

### 1. Connect GitHub to Vercel
- Go to https://vercel.com
- Click "New Project"
- Select "Import Git Repository"
- Choose your GitHub repo
- Click "Import"

### 2. Configure Project
- **Framework Preset**: "Other"
- **Root Directory**: "."
- **Build Command**: Leave empty (static site)
- **Environment Variables**: (if using CDN)
  - `IMAGE_CDN_URL`: `https://your-cdn-domain.com/images/`
  - `VIDEO_CDN_URL`: `https://your-cdn-domain.com/videos/`

### 3. Deploy
- Click "Deploy"
- Your site will be live at: `https://mall-of-america-presentation.vercel.app`

## Media File Handling

### Option A: GitHub (If files fit)
```bash
# Only if total size < 100MB and using Git LFS
git lfs install
git lfs track "*.mp4"
git lfs track "*.webp"
git lfs track "*.jpg"
git add .gitattributes
git add images/ public/video/
git commit -m "Add large media files with Git LFS"
git push origin main
```

### Option B: External CDN (Recommended)
1. Create account on Cloudinary or Bunny CDN
2. Upload images/ and public/video/ folders
3. Update HTML to reference CDN URLs
4. Don't commit media files to git

### Option C: GitHub Releases (If < 2GB)
```bash
# Create a release with media files as artifacts
git tag v1.0.0
git push origin v1.0.0

# Then upload images and videos as release assets
# Users can download via GitHub Releases page
```

## Current Status
✅ HTML optimized and map working
✅ Videos ready in public/video/
✅ Images converted to WebP
✅ Deployment guides created

**Ready to push to GitHub and deploy to Vercel!**
