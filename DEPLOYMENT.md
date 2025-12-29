# Deploy CollabVerse Studio to Vercel

## Quick Setup (5 Minutes)

### Step 1: Push to GitHub
```bash
git add .
git commit -m "Ready for Vercel deployment"
git push origin main
```

### Step 2: Deploy to Vercel

1. Go to **[vercel.com](https://vercel.com)**
2. Click **"Sign Up"** (use your GitHub account - it's free)
3. Click **"Import Project"**
4. Select **"Import Git Repository"**
5. Choose your **CollabVerse Studio** repository
6. Click **"Deploy"**
7. Wait 2-3 minutes ⏳
8. **Done!** You'll get a URL like `https://collabverse-studio.vercel.app`

### Step 3: Connect Your Domain

1. In Vercel dashboard, click your project
2. Go to **"Settings"** → **"Domains"**
3. Click **"Add Domain"**
4. Enter your domain name (e.g., `yourdomain.com`)
5. Vercel will show you DNS records to add

### Step 4: Configure DNS

Go to your domain registrar and add these records:

**For root domain (yourdomain.com):**
- Type: **A**
- Name: **@**
- Value: **76.76.21.21**

**For www subdomain:**
- Type: **CNAME**
- Name: **www**
- Value: **cname.vercel-dns.com**

**Save and wait 5-60 minutes for DNS to update**

### Step 5: Enable HTTPS

Vercel automatically provides free SSL certificates. Just wait for DNS to propagate and HTTPS will be enabled automatically!

---

## Alternative: Deploy via Vercel CLI

```bash
# Install Vercel CLI
npm i -g vercel

# Login
vercel login

# Deploy
vercel --prod
```

---

## Your Site is Ready!

✅ **Free hosting forever**  
✅ **Automatic HTTPS**  
✅ **Auto-deploys on git push**  
✅ **Lightning fast CDN**  
✅ **Custom domain support**

Visit your domain and you're live! 🚀
