# GitHub Deployment Guide

Follow these steps to push your portfolio website to GitHub:

## Step 1: Create a GitHub Repository

1. Go to [GitHub.com](https://github.com) and sign in
2. Click the "+" icon in the top right corner
3. Select "New repository"
4. Name it `portfolio-website` or `your-name-portfolio`
5. Make sure it's set to **Public** (for GitHub Pages hosting)
6. **Don't** initialize with README (we already have one)
7. Click "Create repository"

## Step 2: Prepare Your Files

Your portfolio is ready to push! These files are included:
- ✅ `index.html` - Your complete portfolio website
- ✅ `profile.jpg` - Your professional photo
- ✅ `resume.pdf` - Your downloadable resume
- ✅ `README.md` - Project documentation
- ✅ `.gitignore` - Git ignore rules
- ✅ `replit.md` - Technical notes

## Step 3: Download Files from Replit

1. In Replit, click the three dots menu (⋯) in the file explorer
2. Select "Download as zip"
3. Extract the files to a folder on your computer

## Step 4: Push to GitHub

Open terminal/command prompt in your extracted folder and run:

```bash
# Initialize git repository
git init

# Add all files
git add .

# Make first commit
git commit -m "Initial commit: Complete portfolio website with profile and resume"

# Add your GitHub repository as origin
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

# Push to GitHub
git push -u origin main
```

Replace `YOUR_USERNAME` and `YOUR_REPO_NAME` with your actual GitHub username and repository name.

## Step 5: Enable GitHub Pages (Free Hosting)

1. Go to your repository on GitHub
2. Click on "Settings" tab
3. Scroll down to "Pages" in the left sidebar
4. Under "Source", select "Deploy from a branch"
5. Choose "main" branch and "/ (root)" folder
6. Click "Save"

Your website will be live at: `https://YOUR_USERNAME.github.io/YOUR_REPO_NAME`

## Step 6: Update Contact Information

Before going live, update these placeholder links in `index.html`:
- GitHub link: `https://github.com/YOUR_USERNAME`
- LinkedIn link: `https://linkedin.com/in/abhijith-a-kumar-791925118`
- Email: `abhy.akp@gmail.com`

## Alternative: One-Click Deployment

If you prefer, you can also:
1. Upload files directly through GitHub's web interface
2. Create a new repository and drag & drop your files
3. Commit the changes through the web UI

## Troubleshooting

**If git push fails:**
- Make sure you have Git installed
- Check if you need to authenticate with GitHub
- Try using GitHub Desktop for a GUI approach

**If GitHub Pages doesn't work:**
- Make sure the repository is public
- Check that `index.html` is in the root directory
- Wait a few minutes for deployment to complete

## Next Steps

- Share your live website URL
- Add the live link to your resume
- Update your LinkedIn profile with the portfolio link
- Consider setting up a custom domain (optional)

Your professional portfolio is now ready for the world to see! 🚀