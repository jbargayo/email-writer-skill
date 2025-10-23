# How to Upload to GitHub - Step by Step

Follow these steps exactly to upload your email-writer skill to GitHub.

## PART 1: Create Repository on GitHub (Do this first)

1. Go to https://github.com and log in
2. Click the "+" icon in the top right corner
3. Select "New repository"
4. Fill in the details:
   - Repository name: `email-writer-skill`
   - Description: "Custom Claude skill for creating compelling marketing emails"
   - Choose Public or Private (your choice)
   - **DO NOT** check "Add a README file" (we already have one)
   - **DO NOT** check "Add .gitignore" (we already have one)
   - Click "Create repository"
5. You'll see a page with setup instructions - KEEP THIS PAGE OPEN

## PART 2: Upload Files from Your Computer

### Step 1: Download the Repository Folder
- Download the `email-writer-skill-repo` folder I created (it's ready to go!)
- Extract/unzip it if needed
- Note where you saved it (e.g., Downloads folder)

### Step 2: Open Terminal/Command Prompt
- **Mac**: Open Terminal (Applications > Utilities > Terminal)
- **Windows**: Open Command Prompt or Git Bash
- **Linux**: Open your terminal

### Step 3: Navigate to Your Folder
```bash
cd ~/Downloads/email-writer-skill-repo
```
(Adjust the path to wherever you saved the folder)

### Step 4: Initialize Git
```bash
git init
```

### Step 5: Add All Files
```bash
git add .
```

### Step 6: Create Your First Commit
```bash
git commit -m "Initial commit: Email writer skill v1.0"
```

### Step 7: Connect to GitHub
Replace YOUR-USERNAME with your actual GitHub username:
```bash
git remote add origin https://github.com/YOUR-USERNAME/email-writer-skill.git
```

### Step 8: Push to GitHub
```bash
git branch -M main
git push -u origin main
```

If prompted for credentials:
- Username: Your GitHub username
- Password: Your GitHub Personal Access Token (NOT your regular password)

### Need a Personal Access Token?
1. Go to GitHub Settings > Developer settings > Personal access tokens
2. Click "Generate new token (classic)"
3. Give it a name like "Email Writer Skill"
4. Select "repo" scope
5. Click "Generate token"
6. COPY THE TOKEN (you won't see it again!)
7. Use this token as your password when pushing

## PART 3: Verify It Worked

1. Go to https://github.com/YOUR-USERNAME/email-writer-skill
2. You should see:
   - README.md (your documentation)
   - .gitignore
   - email-writer/ folder with SKILL.md and references/

## Done! 🎉

Your skill is now on GitHub with full version control!

## Making Updates Later

When you want to update your skill:

```bash
# 1. Make your changes to the files
# 2. Navigate to your repo folder
cd ~/path/to/email-writer-skill-repo

# 3. Check what changed
git status

# 4. Add changes
git add .

# 5. Commit with a message
git commit -m "Added new storytelling framework"

# 6. Push to GitHub
git push
```

## Troubleshooting

**Problem**: "git: command not found"
**Solution**: Install Git from https://git-scm.com/downloads

**Problem**: Authentication failed
**Solution**: Use a Personal Access Token instead of your password

**Problem**: "remote origin already exists"
**Solution**: Run `git remote remove origin` then try Step 7 again

Need help? Let me know!
