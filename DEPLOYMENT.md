# Deployment Guide for Blue Lagoon Saloon Website

## 🚀 Free Deployment Options

### Option 1: Vercel (Recommended - Already Configured!)

**Why Vercel?**
- ✅ Already configured with `vercel.json`
- ✅ Perfect for React + Vite apps
- ✅ Free tier with generous limits
- ✅ Automatic deployments from GitHub
- ✅ Custom domain support
- ✅ SSL certificates included

**Steps to Deploy:**

1. **Push your code to GitHub** (if not already done)
   ```bash
   git push -u origin main
   ```

2. **Go to Vercel**
   - Visit: https://vercel.com
   - Sign up/Login with your GitHub account

3. **Import your repository**
   - Click "Add New Project"
   - Select your `Website-Restro` repository
   - Vercel will auto-detect Vite settings
   - Click "Deploy"

4. **That's it!** Your site will be live in ~2 minutes
   - You'll get a URL like: `blue-lagoon-saloon.vercel.app`
   - You can add a custom domain later

---

### Option 2: Netlify (Alternative)

**Why Netlify?**
- ✅ Free tier with good limits
- ✅ Easy GitHub integration
- ✅ Great for React apps
- ✅ Custom domains & SSL

**Steps to Deploy:**

1. **Create `netlify.toml` file** (I can create this for you)
2. **Go to Netlify**
   - Visit: https://www.netlify.com
   - Sign up with GitHub
   - Click "Add new site" → "Import an existing project"
   - Select your repository
   - Build command: `npm run build`
   - Publish directory: `dist`
   - Click "Deploy site"

---

### Option 3: GitHub Pages (Free but requires setup)

**Why GitHub Pages?**
- ✅ Completely free
- ✅ Integrated with GitHub
- ⚠️ Requires some configuration for SPAs

**Steps to Deploy:**

1. **Install gh-pages package**
   ```bash
   npm install --save-dev gh-pages
   ```

2. **Add deploy script to package.json**
   ```json
   "scripts": {
     "deploy": "npm run build && gh-pages -d dist"
   }
   ```

3. **Deploy**
   ```bash
   npm run deploy
   ```

4. **Enable GitHub Pages**
   - Go to repository Settings → Pages
   - Source: `gh-pages` branch
   - Your site: `https://Mandeep-0467.github.io/Website-Restro`

---

### Option 4: Cloudflare Pages (Free & Fast)

**Why Cloudflare Pages?**
- ✅ Free tier
- ✅ Very fast CDN
- ✅ Easy GitHub integration

**Steps:**
1. Go to https://pages.cloudflare.com
2. Sign up with GitHub
3. Select your repository
4. Build settings:
   - Framework preset: Vite
   - Build command: `npm run build`
   - Build output directory: `dist`
5. Click "Save and Deploy"

---

### Option 5: Render (Free tier available)

**Why Render?**
- ✅ Free tier
- ✅ Auto-deploy from GitHub
- ✅ Custom domains

**Steps:**
1. Go to https://render.com
2. Sign up with GitHub
3. New → Static Site
4. Connect your repository
5. Build command: `npm run build`
6. Publish directory: `dist`
7. Click "Create Static Site"

---

## 🎯 Quick Recommendation

**Use Vercel** - It's already configured and the easiest option!

Just:
1. Push code to GitHub
2. Go to vercel.com
3. Import repository
4. Deploy!

Your site will be live in minutes! 🎉

---

## 📝 Notes

- All platforms support custom domains
- SSL certificates are included for free
- Automatic deployments on git push (when connected to GitHub)
- All platforms have generous free tiers for personal projects

