# Deployment Guide for Gensyn Slicer

This guide covers various deployment options for Gensyn Slicer.

## GitHub Pages Deployment

### Method 1: Using GitHub Actions (Recommended)

1. **Create GitHub Actions workflow**
   ```bash
   mkdir -p .github/workflows
   ```

2. **Create deployment workflow** (`.github/workflows/deploy.yml`):
   ```yaml
   name: Deploy to GitHub Pages
   
   on:
     push:
       branches: [ main ]
   
   jobs:
     build-and-deploy:
       runs-on: ubuntu-latest
       
       steps:
         - name: Checkout
           uses: actions/checkout@v3
           
         - name: Setup Node.js
           uses: actions/setup-node@v3
           with:
             node-version: '18'
             cache: 'pnpm'
             
         - name: Install pnpm
           uses: pnpm/action-setup@v2
           with:
             version: 8
             
         - name: Install dependencies
           run: pnpm install
           
         - name: Build
           run: pnpm build
           
         - name: Deploy to GitHub Pages
           uses: peaceiris/actions-gh-pages@v3
           with:
             github_token: ${{ secrets.GITHUB_TOKEN }}
             publish_dir: ./dist
   ```

3. **Enable GitHub Pages**
   - Go to repository Settings > Pages
   - Source: Deploy from a branch
   - Branch: gh-pages

### Method 2: Manual Deployment

1. **Build the project**
   ```bash
   pnpm build
   ```

2. **Deploy dist folder to GitHub Pages**
   - Upload contents of `dist/` folder to `gh-pages` branch
   - Or use `gh-pages` package:
     ```bash
     pnpm add -D gh-pages
     npx gh-pages -d dist
     ```

## Netlify Deployment

### Automatic Deployment

1. **Connect repository to Netlify**
   - Push code to GitHub
   - Connect repository in Netlify dashboard
   - Build command: `pnpm build`
   - Publish directory: `dist`

### Manual Deployment

1. **Build locally**
   ```bash
   pnpm build
   ```

2. **Deploy to Netlify**
   - Drag and drop `dist` folder to Netlify
   - Or use Netlify CLI:
     ```bash
     npm install -g netlify-cli
     netlify deploy --prod --dir=dist
     ```

## Vercel Deployment

1. **Import project**
   - Import from GitHub repository
   - Framework Preset: Vite
   - Build Command: `pnpm build`
   - Output Directory: `dist`

## Firebase Hosting

1. **Install Firebase CLI**
   ```bash
   npm install -g firebase-tools
   ```

2. **Initialize Firebase**
   ```bash
   firebase init hosting
   ```

3. **Configure firebase.json**
   ```json
   {
     "hosting": {
       "public": "dist",
       "ignore": [
         "firebase.json",
         "**/.*",
         "**/node_modules/**"
       ],
       "rewrites": [
         {
           "source": "**",
           "destination": "/index.html"
         }
       ]
     }
   }
   ```

4. **Deploy**
   ```bash
   pnpm build
   firebase deploy
   ```

## Static Site Hosting

For any static hosting service:

1. **Build the project**
   ```bash
   pnpm build
   ```

2. **Upload dist folder**
   - Upload entire `dist` folder contents
   - Ensure `index.html` is at the root

## Environment Variables

No environment variables required for basic deployment.

## Performance Optimization

- The built files are automatically optimized by Vite
- Consider using CDN for faster global delivery
- Enable gzip compression on your hosting platform

## Troubleshooting

### 404 Errors on Refresh
For SPAs, configure your hosting to serve `index.html` for all routes.

### CORS Issues
Ensure your hosting platform supports HTML5 Canvas and WebAudio API.

### Mobile Performance
Test on various mobile devices. Consider reducing particle count for better performance.

---

**Ready to deploy!** Choose your preferred platform and follow the steps above.