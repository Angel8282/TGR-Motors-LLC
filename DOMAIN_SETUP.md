# Domain Setup Guide for TGR Motors

## Domain: tgrmotors.com

This guide will help you connect your custom domain to your TGR Motors website.

---

## Step 1: Register Your Domain

Purchase `tgrmotors.com` from any of these popular registrars:
- **GoDaddy.com**
- **Namecheap.com**
- **Google Domains**
- **Bluehost.com**
- Or any domain registrar of your choice

---

## Step 2: Connect Domain to GitHub Pages

### Option A: Using A Records (GitHub Pages) - FREE

1. Go to your domain registrar's DNS settings
2. Add these **A Records** (point to GitHub's servers):
   ```
   185.199.108.153
   185.199.109.153
   185.199.110.153
   185.199.111.153
   ```

3. Add a **CNAME Record** for www subdomain:
   ```
   Name: www
   Value: Angel8282.github.io
   ```

4. Go to your GitHub repository settings:
   - Repo → Settings → Pages
   - Set "Custom domain" to `tgrmotors.com`
   - Enable "Enforce HTTPS"

5. Wait 24 hours for DNS propagation

### Option B: Using Netlify (FREE - Easier)

1. Sign up at **netlify.com**
2. Click "New site from Git"
3. Connect your GitHub repository
4. Go to Site Settings → Custom Domain
5. Add `tgrmotors.com`
6. Netlify handles DNS automatically

### Option C: Using Vercel (FREE - Fastest)

1. Sign up at **vercel.com**
2. Import your GitHub repository
3. During import, add `tgrmotors.com` as custom domain
4. Vercel handles everything automatically

---

## Step 3: Verify Setup

After DNS propagates (typically 24 hours):
- Visit `tgrmotors.com` in your browser
- Your website should load! 🎉

---

## Common Issues & Solutions

**Issue:** Domain shows "not found" after 24 hours
- **Solution:** Clear your browser cache, try incognito mode, or wait longer

**Issue:** Only www version works
- **Solution:** Ensure A records are set correctly in DNS settings

**Issue:** HTTPS not working
- **Solution:** In GitHub Pages settings, wait a few minutes then enable "Enforce HTTPS"

---

## Contact Support

If you need help:
- GitHub Pages Help: https://docs.github.com/en/pages
- Netlify Support: https://docs.netlify.com
- Vercel Docs: https://vercel.com/docs
