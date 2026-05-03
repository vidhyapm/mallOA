# Mall of America Presentation - Deployment Guide

## Overview
This is a Digideck presentation for Mall of America with an interactive floor map, videos, and images.

## File Structure
```
├── index.html (Main presentation file - 1.38 MB minified)
├── css/ (Stylesheets)
├── js/ (JavaScript libraries)
├── images/ (Optimized WebP/JPG/SVG - ~25-30 MB total)
├── public/video/ (MP4 videos - ~26 MB total)
└── video/ (Additional video resources)
```

## Optimizations Applied
✅ **Map Component**: Fixed malformed HTML tag - map now displays correctly
✅ **Videos**: Moved to public/video/ folder
✅ **Images**: Converted to WebP format for smaller file sizes
✅ **HTML**: Minified for faster delivery

## For Vercel Deployment

### Important Notes:
1. **Large Files**: Videos (26MB total) and images (25-30MB) exceed typical Vercel limits
2. **Recommendation**: Host media files on a CDN (Cloudinary, AWS S3, etc.)

### Steps:
1. Remove or externalize large video files from git
2. Update image/video paths to CDN URLs in HTML
3. Keep only HTML, CSS, and JS files in Vercel deployment
4. Push to GitHub without large media files

### Update Video Paths:
Current paths reference local files. For Vercel, use CDN URLs:
```html
<!-- Before (local) -->
<video data-static-url="public/video/hero1.mp4">

<!-- After (CDN) -->
<video data-static-url="https://your-cdn.com/hero1.mp4">
```

### Update Image Paths:
Convert all JPG/PNG to WebP on CDN:
```html
<!-- Before -->
<img src="/images/Asset10-1694449635072.jpg">

<!-- After (if using Vercel Image Optimization) -->
<img src="/images/Asset10-1694449635072.webp">
```

## Current Issues to Address
- CSS files referenced from external CDN (may have 404s)
- Missing JWPlayer library (external CDN)
- Large video files need external hosting

## Recommended CDN Services
- **Cloudinary**: Automatic image optimization
- **AWS CloudFront**: Video streaming
- **Vercel Image Optimization**: Static image hosting
- **Bunny CDN**: Cost-effective video delivery

## Local Testing
```bash
python -m http.server 8000
# Visit: http://localhost:8000/?roomName=65cc5fb9-eac6-437a-9753-5b9d1499083a#/portfolio/our-properties
```
