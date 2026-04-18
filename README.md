# Viral Video Idea & Script Generator

AI-powered tool to generate viral video ideas and scripts for your niche.

---

## Deploy to Vercel (Free) — Step by Step

### Step 1: Get your Anthropic API key
1. Go to https://console.anthropic.com
2. Sign up / log in
3. Go to "API Keys" → Create a new key
4. Copy the key (starts with `sk-ant-...`)

### Step 2: Upload to GitHub
1. Go to https://github.com and create a free account
2. Click "New repository" → name it `video-idea-generator`
3. Upload all 3 files:
   - `index.html`
   - `vercel.json`
   - `api/generate.js`

### Step 3: Deploy on Vercel
1. Go to https://vercel.com and sign up with your GitHub account
2. Click "Add New Project"
3. Select your `video-idea-generator` repository
4. Click "Deploy" (default settings are fine)

### Step 4: Add your API key
1. In Vercel dashboard → your project → "Settings" → "Environment Variables"
2. Add:
   - Name: `ANTHROPIC_API_KEY`
   - Value: your key from Step 1
3. Click "Save"
4. Go to "Deployments" → click the 3 dots → "Redeploy"

### Done!
Your app is live at: `https://your-project-name.vercel.app`

---

## Files in this project

```
video-idea-generator/
├── index.html          # Frontend (the full UI)
├── vercel.json         # Vercel config
└── api/
    └── generate.js     # Backend proxy (calls Anthropic API)
```

---

## Cost estimate
- Vercel hosting: FREE
- Anthropic API: ~$0.002–0.005 per generation (roughly ₹0.20–0.40)
