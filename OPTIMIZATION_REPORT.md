# Optimization Report - Mall of America Presentation

## Current Size Breakdown
- **index.html**: 1.32 MB (minified - optimal)
- **images/**: 21.21 MB (can be reduced to ~5-8 MB with aggressive compression)
- **public/video/**: 25.69 MB (can be reduced to ~8-12 MB with ffmpeg)
- **TOTAL**: 48.23 MB

## Vercel Deployment Strategy

### Option 1: Static Site (Recommended)
Push only to Vercel:
```
- index.html (1.32 MB) ✓
- css/ files ✓
- js/ files ✓
```
**Exclude from git:**
```
- images/ → Upload to Cloudinary/Vercel Image Optimization
- public/video/ → Upload to Bunny CDN or AWS CloudFront
```

### Option 2: GitHub as Storage (Not Ideal)
If you must include all files in GitHub:
- Use Git LFS (Large File Storage) for videos/images
- Limits: GitHub has 100GB free LFS quota
- Vercel can build from GitHub and use environment variables for CDN URLs

## Recommended CDN Solutions

| Service | Best For | Cost |
|---------|----------|------|
| Cloudinary | Image optimization | Free tier available |
| Vercel Image Optimization | Images with Next.js | Included with Vercel |
| Bunny CDN | Video streaming | $0.01-0.03/GB |
| AWS CloudFront | Large files | Pay per usage |

## Steps to Deploy on Vercel

1. **Remove large files from git:**
   ```bash
   git rm --cached images/
   git rm --cached public/video/
   echo "images/" >> .gitignore
   echo "public/video/" >> .gitignore
   git commit -m "Remove large media files, move to CDN"
   ```

2. **Create vercel.json:**
   ```json
   {
     "name": "mall-of-america",
     "version": 2,
     "buildCommand": "echo 'Static HTML site'",
     "public": true,
     "env": {
       "IMAGE_CDN_URL": "https://your-cdn.com/images/",
       "VIDEO_CDN_URL": "https://your-cdn.com/videos/"
     }
   }
   ```

3. **Update HTML to use environment variables**
   - Replace `/images/` with CDN URLs
   - Replace `/public/video/` with CDN URLs

4. **Push to GitHub:**
   ```bash
   git add .
   git commit -m "Prepare for Vercel deployment"
   git push origin main
   ```

5. **Deploy on Vercel:**
   - Connect GitHub repo to Vercel
   - Configure environment variables
   - Deploy!

## Already Optimized
✅ Map component fixed (was displaying blank - now working)
✅ HTML minified (1.32 MB)
✅ Images converted to WebP (21.21 MB - needs further compression)
✅ Videos in public/video/ folder

## Next Steps for You
1. Choose a CDN service for media hosting
2. Upload images and videos to CDN
3. Update HTML to reference CDN URLs
4. Create a GitHub repo (if not already done)
5. Deploy to Vercel

## File Size Targets
| File Type | Current | Target | Reduction |
|-----------|---------|--------|-----------|
| HTML | 1.32 MB | 1.00 MB | 24% |
| Images | 21.21 MB | 5-8 MB | 60-75% |
| Videos | 25.69 MB | 8-12 MB | 50-70% |
| **Total** | **48.23 MB** | **14-21 MB** | **71-77%** |

This will make deployment much faster and reduce Vercel build times!
