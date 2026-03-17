# Phase 2: Intermediate (Branches and the Cloud)

Now that you can track changes locally, it's time to learn how to experiment safely and share your code with the world.

## Essential Intermediate Commands
- `git branch`: Lists all your local branches. Add `-a` (`git branch -a`) to see both local and remote branches!
- `git checkout [branch-name]`: Switches your working directory to the specified branch. 
  - *Flexibility Tip:* Use `git checkout -b [name]` to create AND switch to a new branch in one quick step!
  - *Flexibility Tip:* Use `git checkout -` to jump back to the branch you were just on (like the "previous channel" button on a TV).
- `git remote add origin [url]`: Links your local repository to a remote repository on GitHub.
- `git push -u origin [branch]`: Uploads your local commits to GitHub. After using `-u` once, you can just type `git push` in the future!

---

## 🚀 Your Intermediate Mission

### Step 1: Branching Out
Branches let you work on features without breaking the "main" code.
Create and switch to a new branch:
```bash
git checkout -b feature/greet-user
```
Open `main.js` and add another `console.log` statement, like `console.log("Welcome to the Mastery Lab")`. 
Then, stage and commit the change:
```bash
git add main.js
git commit -m "Added a welcome message"
```

### Step 2: Set Up GitHub
1. Go to github.com and log in.
2. Create a **new, empty repository** called `Git-Mastery-Lab`. (Do not initialize it with a README or .gitignore—it must be totally empty).
3. Copy the URL of your new repository.

### Step 3: Connect and Push to the Cloud
Link your local repo to the GitHub repo:
```bash
git remote add origin [YOUR_GITHUB_REPO_URL]
```
Now, push your code to GitHub! First, let's push the main branch:
```bash
git checkout main
git push -u origin main
```
*(Note: If your default branch is called `master`, use that instead of `main`)*

Now push the feature branch you just created:
```bash
git checkout feature/greet-user
git push -u origin feature/greet-user
```

Congratulations! Your code is now in the cloud, and you're working with branches. You're ready for the **[Advanced Guide](./advanced.md)**.
