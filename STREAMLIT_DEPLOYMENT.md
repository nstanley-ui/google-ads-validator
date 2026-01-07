# 🚀 Deploy to Streamlit Cloud - Step by Step Guide

## 📋 Prerequisites

- ✅ GitHub account
- ✅ Google Ads API credentials (developer token, OAuth2 credentials, refresh token)
- ✅ This repository pushed to your GitHub account

---

## 🎯 Deployment Steps

### Step 1: Prepare Your Repository

1. **Push this code to GitHub**:
   ```bash
   cd google_ads_streamlit_app
   git init
   git add .
   git commit -m "Initial commit: Streamlit Google Ads Validator"
   git remote add origin https://github.com/YOUR_USERNAME/google-ads-validator.git
   git branch -M main
   git push -u origin main
   ```

### Step 2: Sign Up for Streamlit Cloud

1. Go to **https://share.streamlit.io/**
2. Click **"Sign up"** (use your GitHub account)
3. Authorize Streamlit to access your repositories

### Step 3: Create New App

1. Click **"New app"** button
2. Fill in the form:
   - **Repository**: `YOUR_USERNAME/google-ads-validator`
   - **Branch**: `main`
   - **Main file path**: `streamlit_app.py`
   - **App URL** (optional): Choose a custom subdomain

3. Click **"Deploy!"**

### Step 4: Configure Secrets (CRITICAL!)

While your app is deploying:

1. Click **⚙️ Settings** in the bottom right
2. Click **"Secrets"** tab
3. Paste your Google Ads API credentials:

```toml
[google_ads]
developer_token = "YOUR_DEVELOPER_TOKEN_HERE"
client_id = "YOUR_CLIENT_ID.apps.googleusercontent.com"
client_secret = "YOUR_CLIENT_SECRET_HERE"
refresh_token = "YOUR_REFRESH_TOKEN_HERE"
```

4. Click **"Save"**
5. Your app will automatically restart with secrets loaded

### Step 5: Test Your App

1. Wait for deployment to complete (usually 2-3 minutes)
2. Your app will open automatically at: `https://YOUR_APP.streamlit.app`
3. Test the upload functionality
4. Verify validation works

---

## 🔐 Getting Your Google Ads API Credentials

### A) Developer Token

1. Go to: https://ads.google.com/aw/apicenter
2. Click "Developer Token" → "Request Token"
3. Copy your developer token
4. **Note**: Test account tokens work for testing!

### B) OAuth2 Client ID & Secret

1. Go to: https://console.cloud.google.com/
2. Create a new project (or select existing)
3. Enable "Google Ads API":
   - Navigation menu → APIs & Services → Library
   - Search "Google Ads API"
   - Click "Enable"

4. Create OAuth credentials:
   - APIs & Services → Credentials
   - Click "Create Credentials" → "OAuth client ID"
   - Application type: **Desktop app**
   - Name: "Google Ads Validator"
   - Click "Create"

5. **Download the JSON** or copy:
   - Client ID (ends with `.apps.googleusercontent.com`)
   - Client Secret

### C) Refresh Token

Run this command locally (requires Python):

```bash
pip install google-ads

python -m google.ads.googleads.oauth2.generate_refresh_token \
  --client_id=YOUR_CLIENT_ID \
  --client_secret=YOUR_CLIENT_SECRET
```

**What happens:**
1. Browser opens for authorization
2. Sign in with your Google Ads account
3. Copy the **refresh token** from the terminal

**Paste this token in your Streamlit secrets!**

---

## 📊 App Structure

Your deployed app will have:

```
https://YOUR_APP.streamlit.app/
├── 🔐 Sidebar: API credentials (hidden, from secrets)
├── 📋 Campaign Details form
├── 🎨 Image upload area
├── 📝 Ad copy customization
└── 🚀 Validate button
```

---

## 🔄 Updating Your App

### Method 1: Push to GitHub (Automatic)

```bash
# Make changes locally
git add .
git commit -m "Updated feature X"
git push

# Streamlit Cloud will auto-deploy!
```

### Method 2: Reboot from Streamlit Cloud

1. Go to your app dashboard: https://share.streamlit.io/
2. Find your app
3. Click ⋮ menu → "Reboot"

---

## 🐛 Troubleshooting

### Problem: "Secrets not configured" error

**Solution:**
- Go to app Settings → Secrets
- Verify the TOML format is correct (check brackets and quotes)
- Make sure keys match exactly: `[google_ads]`
- Save and wait for automatic restart

### Problem: "Authentication failed"

**Solutions:**
1. Regenerate refresh token (it expires after 6 months)
2. Check client ID includes full `.apps.googleusercontent.com`
3. Verify developer token is from correct account

### Problem: "Module not found" error

**Solution:**
- Check `requirements.txt` has all dependencies
- Add missing packages and push to GitHub
- Streamlit will rebuild automatically

### Problem: App is slow or timing out

**Solutions:**
- Streamlit Cloud free tier has resource limits
- Consider upgrading to Streamlit Cloud Teams
- Optimize image upload size (compress images)

### Problem: Can't find repository

**Solution:**
- Make sure repository is public (or you're signed in)
- Refresh Streamlit Cloud connection to GitHub
- Settings → GitHub → Reconnect

---

## 💡 Pro Tips

1. **Use Custom Domain**: 
   - Streamlit Cloud Teams allows custom domains
   - Free tier gets `your-app.streamlit.app`

2. **Share Your App**:
   - URL is public by default
   - Share with team members
   - No authentication required (unless you add it)

3. **Monitor Usage**:
   - Check app analytics in Streamlit Cloud dashboard
   - View logs for debugging
   - Set up error notifications

4. **Keep Secrets Safe**:
   - Never commit secrets to Git
   - Use `.gitignore` (already configured)
   - Only store in Streamlit Cloud Secrets

5. **Version Control**:
   - Tag releases: `git tag v1.0.0`
   - Create branches for features
   - Use pull requests for review

---

## 📈 Scaling Considerations

**Free Tier Limits:**
- 1 app
- Shared resources
- Public apps only

**Paid Tiers:**
- Multiple apps
- Private apps
- More resources
- Custom domains
- Priority support

---

## 🆘 Need Help?

- **Streamlit Docs**: https://docs.streamlit.io
- **Community Forum**: https://discuss.streamlit.io
- **GitHub Issues**: https://github.com/YOUR_USERNAME/google-ads-validator/issues

---

## ✅ Quick Checklist

Before deploying, make sure:

- [ ] Code pushed to GitHub
- [ ] `streamlit_app.py` is in root directory
- [ ] `requirements.txt` includes all dependencies
- [ ] Google Ads API credentials ready
- [ ] Secrets configured in Streamlit Cloud
- [ ] Test locally first: `streamlit run streamlit_app.py`

---

**Ready to deploy? Let's go! 🚀**

Visit: **https://share.streamlit.io/** and click "New app"
