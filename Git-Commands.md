###  How to create a new branch and push it to remote repository?

* Make a branch 

`git checkout -b <branch name>`

*  Add to files from local to staging area

`git add .`  // for adding all the files

(or)

`git add <file name>` //for individual files

* Commit the files

`git commit -m "[#<issue number>]<message name>"`

* Push the changes to remote repository

`git push origin <branch name>` 


***

### How to delete a branch locally?

`git branch -d localBranchName`

### How to Delete branch remotely?

`git push origin --delete remoteBranchName`

***

### How to delete the last commit ? 

(a) from local  

`git reset --hard HEAD^`

(or)
 `git reset HEAD^`

(or)

`git reset --hard HEAD~N `

example you are at commit feature/one and to remove this commit use command :-

 `git resert --hard HEAD~1`
***

(b) How to remove last commit from Remote branch after removing from local repo?

`git push origin +HEAD` 

***


### How to Rebase your branch ? 

Go to your branch 

`git rebase <target_branch>`

### Note
* All things of target will come to your branch.
* Makes the  commit history uncluttered.

***

### How to Squash Two commits into one?
[Squash two commits into one commit.](https://stackoverflow.com/questions/2563632/how-can-i-merge-two-commits-into-one-if-i-already-started-rebase)

***

### How to rename your git branch?

* move to the branch to be renamed.

   ``` git branch -m <new_name> ```
 