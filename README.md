# Stack — Web App

The Stack consumer subscription app. Built with Next.js.

## What this is

A fully working web app with:
- **Home tab** — Daily puzzle card, top stories with publication logos, Live lifestyle cards, curated Weekend edit, Inspire me card
- **Know tab** — Four user-need modes (Catch up, Go deeper, Feel something, Take action) with unique card types for each
- **Tab navigation** — Home, Know, Play, Live, Saved
- **PWA support** — Add to home screen on iPhone, launches full-screen with Stack icon

## Deploy to Vercel (15 minutes, free)

### Step 1 — Create a GitHub account (skip if you have one)
Go to https://github.com and sign up.

### Step 2 — Create a new repository
1. Click the **+** button top-right → **New repository**
2. Name it `stack-app`
3. Set it to **Private**
4. Click **Create repository**

### Step 3 — Upload the code
1. On the repo page, click **"uploading an existing file"**
2. Drag the entire contents of this folder into the upload area
3. Click **Commit changes**

Alternatively, if you have git installed:
```bash
cd stack-app
git init
git add .
git commit -m "Stack v1"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/stack-app.git
git push -u origin main
```

### Step 4 — Connect to Vercel
1. Go to https://vercel.com and sign up with your GitHub account
2. Click **Add New → Project**
3. Import your `stack-app` repository
4. Leave all settings as default
5. Click **Deploy**

Vercel will build and deploy. In about 60 seconds you'll get a URL like:
`https://stack-app-xyz.vercel.app`

### Step 5 — Share it
Send that URL to anyone. It works on any phone, any browser. 

To add it to an iPhone home screen:
1. Open the URL in Safari
2. Tap the share button (square with arrow)
3. Tap "Add to Home Screen"
4. It appears as "Stack" with the book-mark icon

## Project structure

```
stack-app/
├── app/
│   ├── globals.css      # Fonts, animations, PWA styles
│   ├── layout.js        # Root layout, metadata, viewport
│   └── page.js          # App shell — tab navigation
├── components/
│   ├── design.js        # Brand palette, typography, tab config
│   ├── Logos.js          # Daily Mail+, The i, New Scientist logos
│   ├── StatusBar.js      # iOS status bar mock
│   ├── TabBar.js         # Bottom tab navigation
│   ├── HomeTab.js        # Home screen content
│   ├── KnowTab.js       # Know section with 4 modes
│   └── PlaceholderTab.js # Coming soon placeholder
├── public/
│   ├── manifest.json     # PWA manifest
│   ├── icon-192.png      # App icon (small)
│   └── icon-512.png      # App icon (large)
├── jsconfig.json         # Path aliases
├── next.config.js        # Next.js config
└── package.json          # Dependencies
```

## Local development

```bash
npm install
npm run dev
```

Opens at http://localhost:3000

## What's next

- [ ] Connect real content via RSS/API
- [ ] Build the daily puzzle (word game)
- [ ] Build the Live tab (recipes, money, health tools)
- [ ] Add article reading view
- [ ] User accounts and saved articles
- [ ] Push notifications
