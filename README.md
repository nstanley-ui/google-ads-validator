# 🎨 Google Ads Creative Validator - Streamlit Web App

A beautiful web interface to validate Google Ads creatives **before** they go live. Upload your images, check policy compliance, and never risk spending money on disapproved ads.

🌐 **[Live Demo](https://your-app.streamlit.app)** (Coming soon!)

## ✨ Features

- 🖱️ **Drag & Drop Upload** - No command line needed
- 🔒 **100% Safe** - All ads created with PAUSED status
- ⚡ **Real-time Validation** - See results instantly
- 🎯 **Visual Feedback** - Clear approval/rejection status
- 🔐 **Secure** - Credentials stored in Streamlit Secrets

## 🚀 Deploy to Streamlit Cloud

### Step 1: Fork/Clone This Repository

```bash
git clone https://github.com/nstanley-ui/google_ads_api_checker.git
cd google_ads_api_checker
```

### Step 2: Push to Your GitHub

```bash
git remote set-url origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

### Step 3: Deploy on Streamlit Cloud

1. Go to **[share.streamlit.io](https://share.streamlit.io/)**
2. Click **"New app"**
3. Select your repository
4. Set **Main file path**: `streamlit_app.py`
5. Click **"Deploy"**

### Step 4: Configure Secrets

In your Streamlit Cloud app:

1. Click **⚙️ Settings** → **Secrets**
2. Paste this configuration (with your actual credentials):

```toml
[google_ads]
developer_token = "YOUR_DEVELOPER_TOKEN"
client_id = "YOUR_CLIENT_ID.apps.googleusercontent.com"
client_secret = "YOUR_CLIENT_SECRET"
refresh_token = "YOUR_REFRESH_TOKEN"
```

3. Click **Save**
4. Your app will automatically restart

**Done!** Your app is now live! 🎉

---

## 💻 Run Locally

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Configure Secrets

Copy the example secrets file:

```bash
cp .streamlit/secrets.toml.example .streamlit/secrets.toml
```

Edit `.streamlit/secrets.toml` with your Google Ads API credentials.

### 3. Run the App

```bash
streamlit run streamlit_app.py
```

Open your browser to `http://localhost:8501`

---

## 🔑 Getting Google Ads API Credentials

### 1. Developer Token

1. Go to [Google Ads API Center](https://ads.google.com/aw/apicenter)
2. Apply for a developer token
3. Copy your token

### 2. OAuth2 Credentials

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project
3. Enable "Google Ads API"
4. Create OAuth 2.0 Client ID (Desktop app)
5. Download credentials

### 3. Generate Refresh Token

```bash
python -m google.ads.googleads.oauth2.generate_refresh_token \
  --client_id=YOUR_CLIENT_ID \
  --client_secret=YOUR_CLIENT_SECRET
```

Copy the refresh token from the output.

---

## 📋 How to Use

1. **Enter Campaign Details**
   - Customer ID (e.g., `3106590821`)
   - Campaign ID (e.g., `23438621203`)
   - Ad Group Name (default: `Creative_Validator_Bin`)

2. **Upload Your Creative**
   - Drag and drop your image
   - Supports: JPG, PNG, GIF
   - Max size: 5120 KB

3. **Customize Ad Copy** (Optional)
   - Headlines, descriptions, business name
   - Or use the defaults

4. **Click "Validate Creative"**
   - Watch the progress bar
   - Get instant results

5. **Check Status in Google Ads**
   - Click the campaign link
   - Find your PAUSED ad
   - ✅ "Eligible" = Passed
   - ❌ "Disapproved" = Failed (see reason)

---

## 📁 Project Structure

```
google_ads_streamlit_app/
├── streamlit_app.py              # Main application
├── requirements.txt              # Python dependencies
├── .streamlit/
│   └── secrets.toml.example      # Secrets template
├── .gitignore                    # Git ignore rules
└── README.md                     # This file
```

---

## 🐛 Troubleshooting

### "Secrets not configured"
- Make sure you've added secrets in Streamlit Cloud settings
- Or created `.streamlit/secrets.toml` locally

### "Authentication failed"
- Verify your credentials are correct
- Regenerate refresh token if needed

### "Image upload failed"
- Check image format (JPG, PNG, GIF)
- Ensure file size < 5120 KB
- Try a different image

### App won't start
- Check `requirements.txt` is present
- Verify `streamlit_app.py` is in root directory
- Check Streamlit Cloud build logs

---

## 🔗 Resources

- [Streamlit Documentation](https://docs.streamlit.io)
- [Google Ads API Docs](https://developers.google.com/google-ads/api/docs/start)
- [Google Ads Policies](https://support.google.com/adspolicy/answer/6008942)
- [GitHub Repository](https://github.com/nstanley-ui/google_ads_api_checker)

---

## 📄 License

MIT License - See [LICENSE](LICENSE) file

---

## 🤝 Contributing

Contributions welcome! Please open an issue or submit a pull request.

---

## ⚠️ Disclaimer

This tool is for validation purposes only. Always review Google Ads policies and ensure compliance.

---

Made with ❤️ using [Streamlit](https://streamlit.io)
