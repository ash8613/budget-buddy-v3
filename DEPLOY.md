# Budget Buddy - Deployment Guide

## Quick Deploy Options

### Option 1: Netlify (Easiest - Free)
1. Go to https://app.netlify.com/drop
2. Drag the entire `budget-buddy-pwa` folder onto the page
3. Done! You get a URL like `https://random-name.netlify.app`
4. (Optional) Click "Site settings" to change the URL name

### Option 2: GitHub Pages (Free)
1. Create a new repo on GitHub (e.g., `budget-buddy`)
2. Upload ALL files from this folder to the repo
3. Go to Settings > Pages > Source: "main" branch > Save
4. Your app will be at `https://yourusername.github.io/budget-buddy/`

### Option 3: Vercel (Free)
1. Go to https://vercel.com
2. Import from GitHub or drag & drop
3. Done! Auto-deploys on every push

### Option 4: Cloudflare Pages (Free)
1. Go to https://pages.cloudflare.com
2. Connect your GitHub repo
3. Build settings: leave empty (static site)
4. Deploy!

---

## Adding to iPhone Home Screen (Safari)

1. Open the app URL in **Safari** on your iPhone
2. Tap the **Share** button (square with arrow pointing up)
3. Scroll down and tap **"Add to Home Screen"**
4. Name it "Budget Buddy" and tap **Add**
5. The app icon appears on your home screen!
6. It opens in full-screen mode (no browser bar)

## Adding to Android Home Screen (Chrome)

1. Open the app URL in **Chrome**
2. Tap the **three dots** menu
3. Tap **"Add to Home Screen"** or **"Install App"**
4. Tap **Add**

---

## Files in this folder

- `index.html` - The main app (everything is in this one file)
- `manifest.json` - PWA configuration (app name, icons, etc.)
- `sw.js` - Service worker for offline support
- `icons/` - App icons in various sizes
- `generate-icons.html` - Helper to regenerate icons if needed

## Data Storage

- All data is stored in `localStorage` on each device
- Data does NOT sync between devices
- Use the Settings (gear icon) to Export/Import data between devices
- Export creates a JSON backup file
- Import restores from a backup file

## Customization

The app comes with sample budget data. Users can:
- Edit all amounts (salary, expenses, savings targets)
- Add/remove months
- Add/remove expenses and categories
- Customize rules
- Set their own savings goals
