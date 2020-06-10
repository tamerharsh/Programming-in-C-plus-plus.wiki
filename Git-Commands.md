* Create New branch

`git checkout -b <branch name>`

* Add to files from local to staging area

`git add .`  // for adding all the files

(or)

`git add <file name>` //for individual files

* Commit the files

`git commit -m "[#<issue number>]<message name>"`

* Push the changes to remote repository

`git push origin <branch name>` 

* Rename git branch name
 
` git branch -m new-name`

***

* Delete a branch locally

`git branch -d localBranchName`

* Delete branch remotely

`git push origin --delete remoteBranchName`

***

* How to delete the last commit 

(a) from local  

`git reset --hard HEAD^`
(or)
 `git reset HEAD^`

***

(b) Remove last commit from Remote branch after removing from local repo

`git push origin +HEAD` 

***

* Rebase 

Go to your branch 

`git rebase <target_branch>`
### Note
* All things of target will come to your branch.
* Makes the  commit history uncluttered.

### Sqaush Two commits into one.
[Squash two commits into one commit.](https://stackoverflow.com/questions/2563632/how-can-i-merge-two-commits-into-one-if-i-already-started-rebase)

