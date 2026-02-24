# Mille Wen — Deploy Instructions

## File structure
```
mille-wen-deploy/
├── api/
│   └── chat.js         ← server that holds your API key safely
├── public/
│   ├── index.html      ← the entire app
│   ├── manifest.json   ← makes it installable on phone
│   ├── sw.js           ← offline support
│   └── icons/          ← app icons
└── vercel.json         ← Vercel config
```

## Deploy (4 steps)

### 1. Upload to GitHub
- github.com → New repository → name it `mille-wen`
- Click "uploading an existing file"
- Drag the entire `mille-wen-deploy` folder contents → Commit

### 2. Deploy on Vercel
- vercel.com → sign up free with GitHub
- "Add New Project" → import `mille-wen` → Deploy
- Wait 30 seconds → you get a URL like `mille-wen.vercel.app`

### 3. Add your API key (IMPORTANT)
- In Vercel dashboard → your project → Settings → Environment Variables
- Click "Add New"
- Name:  ANTHROPIC_KEY
- Value: sk-ant-...your key...
- Click Save
- Go to Deployments → click the 3 dots → Redeploy

### 4. Install on your phone
**Android Chrome:** open your URL → 3-dot menu → "Add to Home Screen"
**iPhone Safari:** open your URL → Share button → "Add to Home Screen"

Done ✓ — red 汉 icon on your home screen, opens like a real app
