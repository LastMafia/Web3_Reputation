# 🚨 IMPORTANT: How to Upload to GitHub

## The Problem
GitHub's web interface sometimes doesn't include folders when you drag files.

## Solution: Upload Files Properly

### Method 1: Upload via GitHub Desktop (Easiest)

1. **Download GitHub Desktop**
   - Go to: https://desktop.github.com/
   - Install it (takes 2 minutes)

2. **Create Repository**
   - Open GitHub Desktop
   - Click "Create New Repository"
   - Name: `web3-tracker`
   - Choose location on your computer
   - Click "Create Repository"

3. **Add Your Files**
   - Copy ALL files from this folder into the repository folder
   - GitHub Desktop will show all changes
   - Make sure you see the `assets` folder with 5 images

4. **Push to GitHub**
   - Write commit message: "Initial commit"
   - Click "Commit to main"
   - Click "Publish repository"
   - Done! ✅

### Method 2: Upload via Command Line (For Developers)

```bash
cd path/to/web3-tracker
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/web3-tracker.git
git push -u origin main
```

### Method 3: Upload via GitHub Web (Manual)

**Step 1: Create Repository**
1. Go to github.com
2. Click "New repository"
3. Name it: `web3-tracker`
4. Click "Create repository"

**Step 2: Upload index.html**
1. Click "Add file" → "Upload files"
2. Drag `index.html`
3. Commit

**Step 3: Create assets folder**
1. Click "Add file" → "Create new file"
2. Type: `assets/README.txt`
3. Add any text
4. Commit

**Step 4: Upload images to assets**
1. Click on the `assets` folder
2. Click "Add file" → "Upload files"
3. Drag all 5 .jpg files:
   - aztec.jpg
   - espresso.jpg
   - megaeth.jpg
   - monad.jpg
   - openmind.jpg
4. Commit
5. Done! ✅

## Verify It Worked

After uploading, your repository should show:
```
web3-tracker/
├── index.html
├── assets/
│   ├── aztec.jpg
│   ├── espresso.jpg
│   ├── megaeth.jpg
│   ├── monad.jpg
│   ├── openmind.jpg
│   └── README.txt
└── README.md
```

## Then Deploy to Vercel

1. Go to vercel.com
2. Click "New Project"
3. Connect your GitHub account
4. Select `web3-tracker` repository
5. Click "Deploy"
6. Done! Images will work! ✅

---

**Recommended: Use GitHub Desktop - it's the easiest way and guarantees all folders upload correctly!**
