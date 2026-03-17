# Phase 3: Advanced (Collaboration & Conflict Resolution)

This is where you move from "solo coder" to "team player." Here you will learn the core of GitHub collaboration: the Pull Request (PR) and Merge Conflicts.

## Essential Advanced Concepts
- **Pull Request (PR)**: A request to merge code from one branch into another, usually on GitHub. It allows others to review your code before it's merged.
- **Merge Conflict**: Happens when Git doesn't know how to merge two branches automatically (usually because the same line of code was edited differently in both branches).

---

## 🚀 Your Advanced Mission

### Step 1: Create a Pull Request (PR)
You pushed your `feature/greet-user` branch to GitHub in the intermediate phase. 
1. Go to your repository on github.com.
2. You should see a green button that says **"Compare & pull request"**. Click it!
3. Add a title and description, then click **"Create pull request"**.
4. You can merge it right there on GitHub, but let's do something more fun—let's create a merge conflict locally.

### Step 2: The Setup for a Merge Conflict
To practice fixing conflicts, we need to cause one.
1. Switch back to your `main` branch locally:
```bash
git checkout main
```
2. Open `main.js` and modify the first `console.log("Hello User! Welcome to the Dummy App.")` statement to instead say `console.log("Hello GitHub Conflicter!")`.
3. Stage and commit this change on the main branch:
```bash
git add main.js
git commit -m "Changed greeting directly on main"
```

### Step 3: Cause the Conflict!
Now, you have completely different code on line 1 in your `main` branch compared to your `feature/greet-user` branch.
Attempt to merge your feature branch into main:
```bash
git merge feature/greet-user
```
**🚨 BOOM! CONFLICT!** Git will complain that there is an "Automatic merge failed" in `main.js`.

*Flexibility Tip:* If you ever get into a merge that is too scary and you want to just back out, use `git merge --abort` to return everything to exactly how it was before you tried to merge.

### Step 4: Resolve the Conflict
1. Open `main.js` in your code editor.
2. You will see Git's conflict markers. It looks something like this:
```js
<<<<<<< HEAD
console.log("Hello GitHub Conflicter!")
=======
console.log("Hello User! Welcome to the Dummy App.")
console.log("Welcome to the Mastery Lab")
>>>>>>> feature/greet-user
```
3. Git is asking: *"Which version do you want to keep?"*
4. Delete the weird markers (`<<<<<<<`, `=======`, `>>>>>>>`) and manually edit the code so it looks exactly how you want the final, combined version to look.
5. Save the file.

### Step 5: Complete the Merge
Once the file is fixed, tell Git you've resolved the problem by staging the file and finishing the commit:
```bash
git add .
git commit -m "Resolved merge conflict between main and feature branch"
```

*Flexibility Tip:* You don't always have to merge. Sometimes you might want to `rebase` instead, but that's a story for another lab! For now, stick to `merge`.


**🎉 YOU DID IT!** 
You have successfully initialized a repo, branched, connected to the cloud, and survived a merge conflict! You are well on your way to Git mastery.
