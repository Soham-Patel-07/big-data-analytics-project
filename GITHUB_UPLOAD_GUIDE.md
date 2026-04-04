# How to Upload Project Files to GitHub

A complete step-by-step guide to upload your Big Data Analytics project to GitHub.

---

## Step 1: Create GitHub Account

1. Open your browser and go to [github.com](https://github.com)
2. Click on **"Sign up"** button
3. Enter your email address
4. Create a password
5. Choose a username
6. Complete the verification process
7. Choose the **free plan** (Personal)
8. Click **"Complete setup"**

---

## Step 2: Create a New Repository

1. Log in to your GitHub account
2. Click the **"+"** icon in the top-right corner
3. Select **"New repository"**
4. Enter repository name: `Big-Data-Analytics-Project`
5. Add description (optional): "MSc Big Data Analytics - Web Log Analysis Project"
6. Choose **Public** (so your tutor can see it)
7. Check the box: **"Add a README file"**
8. Click **"Create repository"**

---

## Step 3: Install Git on Your Computer

### Windows:
- Download Git from [git-scm.com](https://git-scm.com)
- Run the installer
- During installation, choose **"Git Bash Here"** option
- Click Next through all default settings

### Mac:
- Open Terminal
- If Git is not installed, it will prompt you to install
- Or run: `brew install git`

### Linux (Ubuntu):
```bash
sudo apt update
sudo apt install git
```

---

## Step 4: Configure Git

Open Git Bash (Windows) or Terminal (Mac/Linux) and run:

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

Replace with your actual name and email.

---

## Step 5: Download Repository Files from GitHub

1. Go to your GitHub repository page
2. Click the **"Code"** button (green)
3. Click **"Download ZIP"**
4. Extract the ZIP file to your desired location
5. You will have a folder with your repository

---

## Step 6: Copy Your Project Files

Copy these files into the downloaded repository folder:
- `Group_ID_26.html`
- `README.md`
- `PROJECT_DOCUMENTATION.md`
- `COMBINED_WORK_SUMMARY.md`

Make sure all files are in the same folder as the `README.md` that GitHub created.

---

## Step 7: Open Git in Your Project Folder

1. Right-click inside your project folder
2. Select **"Git Bash Here"** (Windows)
   - Or in Terminal: `cd path/to/your/folder`
3. A command window will open

---

## Step 8: Initialize Git Repository

Run this command in the terminal:
```bash
git init
```

---

## Step 9: Add Files to Git

Add all your project files:
```bash
git add .
```

This adds all files in the folder to Git.

---

## Step 10: Check Status (Optional)

To see which files are being tracked:
```bash
git status
```

You should see your files listed in green.

---

## Step 11: Commit Your Changes

Write a message describing your upload:
```bash
git commit -m "Initial commit - Big Data Analytics Web Log Analysis Project"
```

---

## Step 12: Connect to GitHub

Link your local repository to GitHub:
```bash
git remote add origin https://github.com/YOUR_USERNAME/Big-Data-Analytics-Project.git
```

**Important:** Replace `YOUR_USERNAME` with your actual GitHub username.

---

## Step 13: Push Files to GitHub

Upload your files to GitHub:
```bash
git push -u origin master
```

Or if it asks for master/main:
```bash
git push -u origin main
```

---

## Step 14: Verify Upload

1. Go to your GitHub repository page in your browser
2. Refresh the page
3. You should see all your files listed:
   - Group_ID_26.html
   - README.md
   - PROJECT_DOCUMENTATION.md
   - COMBINED_WORK_SUMMARY.md
   - (and the original README.md from GitHub)

---

## Alternative Method: Using GitHub Desktop

### If you prefer a graphical interface:

1. Download **GitHub Desktop** from [desktop.github.com](https://desktop.github.com)
2. Install and sign in with your GitHub account
3. Click **"Add a Local Repository"**
4. Select your project folder
5. Click **"Publish repository"**
6. Enter repository name: `Big-Data-Analytics-Project`
7. Add description (optional)
8. Click **"Publish"**

---

## Troubleshooting

### Issue: "Permission denied" when pushing
- Make sure your GitHub username is correct
- You may need to create a Personal Access Token

### Issue: Files not showing
- Make sure you ran `git add .` first
- Check with `git status`

### Issue: Wrong branch
- Use `git branch` to see your branch
- Default is usually `master` or `main`

---

## Summary of Commands

```bash
# Initialize
git init

# Add files
git add .

# Commit
git commit -m "Your message"

# Connect (do once)
git remote add origin https://github.com/USERNAME/REPO_NAME.git

# Upload
git push -u origin master
```

---

## After Uploading

Your project is now live on GitHub! You can:
- Share the repository link with your tutor
- Add more commits later if you make changes
- Access your project from any computer

**Repository URL format:**
`https://github.com/YOUR_USERNAME/Big-Data-Analytics-Project`

---

*Follow these steps carefully and your project will be successfully uploaded to GitHub!*