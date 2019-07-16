Here you can find the most important git commands that we use during our project as well as other information about the work with branches.
## Git Commands <br>
**To get the latest code from the current branch**<br>
```
git pull origin master
```
**To commit and push local changes to the current branch**<br>
```
git add file names
git commit -m “commit message” 
git push origin branch_name
``` 
"branch_name" is only a placeholder for the actual branch name.<br>

**Switch to a different branch**<br>
```
git checkout branch_name
```
In case git can't switch to the branch although you're sure you typed in the correct name, do `git pull` and then try `git checkout branch name` again.<br><br>
**Check the status of your working directory**<br>
```
git status
```
**Create a new branch**<br>
```
git checkout -b branch-creator/branch_name
```
One example: `myri/fix-css-styles`<br><br>
**Push branch for the first time**<br>
You do this to establish a connection between your local branch and the repository in GitHub. As long as you don't set the upstream, GitHub doesn't know about your new branch and your team members won't be able to pull it either. This needs to be done only once per branch.<br>
```
git push --set-upstream origin branch-creator/branch_name
```

**List all branches**<br>
```
git branch
```

**Stash changes**<br>
Before switching branches the working directory in git needs to be clean. If you have uncommitted changes but want to switch branches use 
```
git stash
```
to clean up your working directory without loosing your changes. You can get them back with 
```
git stash pop
```
If you want to see what is in your latest stash, use
```
git stash show 
```

## Branches <br>
In order to make sure our master-branch is stable everyone of us should work in their own branches. Our naming convention is `branch-creator/feature-name`. Eg: `kolja/fix-css-styles`. That way we see right away whose branch it is and what’s being worked on in that particular branch. For a different feature a new branch is created. We don’t directly push changes to master, only to the branch, where it gets reviewed before we merged it into master.<br>
To keep the commit history of the project clean we need to be diligent about what we do in the branches. As mentioned above each feature has its own branch. If someone notices an unrelated typo or bug, etc while working in a branch we should open a new issue on the project board for fixing the typo/bug.

## Commit message <br>
Commit messages should be short, but descriptive and are written in present tense. Eg. “Update db schema” or “Fix typo in title”. 