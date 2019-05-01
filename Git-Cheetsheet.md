## Commands <br>
`git pull`<br>
`git add / git commit -m “commit message” / git push origin branchname`<br>
`git checkout branchname`<br>
`git status`<br>
`git checkout -b branchname`<br>
`git stash / git stash show / git stash list / git stash pop`<br>
`git log`<br>
`git diff`<br>
`git blame`<br>
## Branches <br>
In order to make sure our master-branch is stable everyone of us should work in their own branches. Our naming convention is `branchcreator/feature-name`. Eg: `kolja/fix-css-styles`. That way we see right away whose branch it is and what’s being worked on in that particular branch. For a different feature a new branch is created. We don’t directly push changes to master, only to the branch, where it gets reviewed before we merged it into master.<br>
To keep the commit history of the project clean we need to be diligent about what we do in the branches. As mentioned above each feature has its own branch. If someone notices an unrelated typo or bug, etc while working in a branch we should open a new issue on the project board for fixing the typo/bug.

## Commit message <br>
Commit messages should be short, but descriptive and are written in present tense. Eg. “Update db schema” or “Fix typo in title”. 