# 🚀 Quick Deploy to Vercel

## 5-Minute Deployment Guide

### Step 1: Prepare Your Repository
```bash
# Navigate to your project folder
cd "e:/New folder/Letter"

# Initialize git (if not already done)
git init

# Add all files
git add .

# Make first commit
git commit -m "Love Letter App - Initial commit"

# Create main branch
git branch -M main
```

### Step 2: Upload to GitHub
1. Go to [github.com/new](https://github.com/new)
2. Create a new repository called `love-letter` (or any name)
3. Follow GitHub's instructions to push your code:
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/love-letter.git
   git push -u origin main
   ```

### Step 3: Deploy to Vercel
1. Go to [vercel.com](https://vercel.com)
2. Click **"New Project"**
3. Click **"Import Git Repository"**
4. Select your `love-letter` repository
5. Click **"Import"**
6. Vercel will auto-detect the settings ✅
7. Click **"Deploy"**
8. Wait for deployment to complete (~30 seconds)
9. Get your live URL! 🎉

### Your Live Links:
- **Sender (create letters)**: `https://your-project.vercel.app/sender.html`
- **Share receiver links** generated from the sender page

### Example Generated Receiver Link:
```
https://your-project.vercel.app/receiver.html?d=eyJtc2ciOiJJIGxvdmUgeW91In0=
```

## Alternative: One-Click Deploy

Click this button to deploy directly (if you set up git):

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/import/project?template=https://github.com/YOUR_USERNAME/love-letter)

## Troubleshooting

### Files not found after deploy?
- Ensure file names match exactly: `sender.html` and `receiver.html`
- Check that files are committed to git
- Redeploy from Vercel dashboard

### Links not working?
- Test link format: `yourdomain.com/receiver.html?d=...`
- Verify sender and receiver files are in root directory
- Check browser console for errors

### Vercel says "No builds"?
- This is normal! 
- Vercel detects it's a static site
- Your HTML files are deployed as-is
- No build step needed ✅

## Custom Domain (Optional)

1. In Vercel dashboard, go to your project
2. Click **Settings** → **Domains**
3. Add your custom domain
4. Follow DNS configuration steps
5. Done! Now use your custom domain

## Environment Variables (Optional)

Your app doesn't need any, but you can:
1. Go to **Settings** → **Environment Variables**
2. Add any custom values
3. No staging needed - all frontend

---

**Your Love Letter App is now live! 💕**

Share the sender link with others to create letters, or share specific receiver links to display them.

**Questions?** Check the main [README.md](README.md) for full documentation.
