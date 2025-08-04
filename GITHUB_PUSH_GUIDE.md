# Push Replit Project to GitHub

## Method 1: Using Replit's Git Integration (Easiest)

1. **In your Replit project**, click the **Version Control** tab (Git icon on left sidebar)
2. **Click "Create a Git Repo"** if you haven't already
3. **Click "Connect to GitHub"** 
4. **Create new repository** or connect to existing one
5. **Push to GitHub** - Replit handles everything automatically

## Method 2: Manual Git Commands

If the above doesn't work, use the Shell tab in Replit:

```bash
# Initialize git (if not already done)
git init

# Add all files
git add .

# Make initial commit
git commit -m "Initial commit - Grok web automation project"

# Add your GitHub repository as remote
git remote add origin https://github.com/yourusername/your-repo-name.git

# Push to GitHub
git push -u origin main
```

## Method 3: GitHub CLI (if installed)

```bash
# Create repo directly from Replit
gh repo create your-repo-name --public
git push -u origin main
```

## What Gets Pushed

Your entire project including:
- All source code
- Configuration files (vercel.json, etc.)
- Package.json and dependencies
- Everything needed for Vercel deployment

## After Pushing to GitHub

1. **Go to Vercel.com**
2. **Click "New Project"**
3. **Import from GitHub** - select your repository
4. **Vercel auto-detects** your project settings
5. **Add environment variables**
6. **Deploy!**

The easiest way is Method 1 using Replit's built-in Git integration.