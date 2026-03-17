# Phase 1: The Basics (Local Foundation)

Before touching the cloud (GitHub), you need to understand the local "Three Trees" of Git. 
Your goal is to complete this mission entirely in your terminal!

## Important Concepts
- **Git** is the actual version control system on your computer. It creates a history of your project.
- **GitHub** is a cloud-based hosting service for Git repositories. 

## Essential Basic Commands
- `git init`: Initializes a brand new, empty Git repository in the current folder.
- `git status`: The most important command! Shows the current state of your working directory.
- `git add [file]`: Moves files to the Staging Area, preparing them to be committed. 
  - *Flexibility Tip:* Use `git add .` to quickly stage **all** modified files in your folder.
- `git reset [file]`: Made a mistake staging? This unstages a file. 
  - *Flexibility Tip:* Use `git reset .` to unstage everything!
- `git commit -m "message"`: Takes a "snapshot" of your staged changes and saves them permanently.
  - *Flexibility Tip:* If you made a typo in your last commit message, use `git commit --amend -m "new message"` to fix it!

---

## 🚀 Your Basic Mission

### Step 1: Initialize the Repository
Open your terminal, navigate to the `Git-Mastery-Lab` folder, and initialize the Git repository:
```bash
git init
```

### Step 2: Check the Status
Run this command—you should use this constantly to see what's happening.
```bash
git status
```

### Step 3: Make Your First Commit
We have a starter file here called `main.js`. Open it in a code editor and add or update a simple `console.log("Hello Git!")` statement.
Now, stage the file and commit it:
```bash
git add main.js
git commit -m "My first commit: added console.log statement"
```

### Step 4: Verify Your Work
Check that your commit was saved:
```bash
git log
```

Once you've done this, you've mastered the local basics! Proceed to the **[Intermediate Guide](./intermediate.md)**.
