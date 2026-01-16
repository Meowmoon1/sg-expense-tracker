# SG Expense Tracker 🇸🇬💰

A Progressive Web App (PWA) for tracking daily expenses in Singapore Dollars with gamified savings goals.

## Features

- 📊 **Dashboard** - Quick overview of today, weekly, and monthly spending
- 💸 **Expense Tracking** - Log expenses with 6 categories (Food, Travel, Entertainment, Subscriptions, Housing, Bills)
- 📈 **Analytics** - Charts showing spending trends, category breakdowns, and patterns
- 🎯 **Gamified Savings Goals** - Set goals, track progress, earn XP and achievements
- 📁 **Import/Export** - Excel file support for easy data management
- 📱 **PWA** - Install on your iPhone/Android for native app experience

## Deploy to GitHub Pages

### Step 1: Create a new GitHub repository

1. Go to [github.com/new](https://github.com/new)
2. Name it `sg-expense-tracker` (or any name you prefer)
3. Keep it **Public** (required for free GitHub Pages)
4. Don't initialize with README (we already have files)
5. Click **Create repository**

### Step 2: Upload the files

**Option A: Using GitHub Web Interface (Easiest)**
1. In your new empty repo, click **"uploading an existing file"**
2. Drag and drop ALL files from this folder:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icons/` folder (with all PNG files)
3. Click **Commit changes**

**Option B: Using Git Command Line**
```bash
cd sg-expense-tracker
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/sg-expense-tracker.git
git push -u origin main
```

### Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** → **Pages** (in the left sidebar)
3. Under "Source", select **Deploy from a branch**
4. Select **main** branch and **/ (root)** folder
5. Click **Save**
6. Wait 1-2 minutes for deployment

Your app will be live at: `https://YOUR_USERNAME.github.io/sg-expense-tracker/`

## Add to iPhone Home Screen

1. Open Safari on your iPhone
2. Go to your GitHub Pages URL
3. Tap the **Share** button (square with arrow)
4. Scroll down and tap **"Add to Home Screen"**
5. Name it "SG Expenses" and tap **Add**

The app will now appear on your home screen and work offline!

## Tech Stack

- Vanilla HTML/CSS/JavaScript
- Chart.js for visualizations
- SheetJS (xlsx) for Excel import/export
- Service Worker for offline support
- LocalStorage for data persistence

## License

MIT - Feel free to modify and use!
