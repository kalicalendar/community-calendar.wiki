One vital point of our process will be merges into the master branch and the corresponding pull requests. Before a branch gets merged back to master, the changes need to be reviewed by another team member. Steps creating a pull request and merge branch into master:
```
(myri/fix-css-styles) git add file names
(myri/fix-css-styles) git commit -m "commit message"
(myri/fix-css-styles) git push origin myri/fix-css-styles
(myri/fix-css-styles) git status
# status should be clean
```
Then open our [repository](https://github.com/ruby-stars/community-calendar). It should you automatically show you the page where you can create a pull request. You do that by clicking the green button _Create pull request_.<br>
Now the merge request should get assigned to another team member who will review it. If everything looks ok and no merge conflicts appear the reviewer can approve the pull request and afterwards confirm the merge to master with another click on the corresponding button. <br>
After the merge all team members should pull the latest changes from master into their local system. Here a reminder of the commands:
```
git checkout master
git pull origin master
```