# How our repo will look like



# GITHUB CHEATSHEET
_updating remote/origin pointers:_

**git fetch --all (this will only update the remote/origin pointers your code will not changed)**

_updating local dev:_   	

**git checkout dev (going into your local dev branch)**  
**git pull (updating your local dev with the remote/origin dev)**  
  
_if you want to push local changes to your remote/origin branch:_
_*This should happen if you are in your own branch*_
_if you are not in your branch then do a:_
  
**git checkout <your branch> (to go into your branch)**  
**git status (to check what modifications were made)**  
**git add <fileNames> (adding the file we want to include in the commit)**  
**git status (to check that our files are added to the commit)**  
**git commit -m "message" (this will prepare the commit with the files we have added above)**  
**git push (this will push the commit prepared to the remote/origin branch)**  
  
_*ALWAYS MAKE SURE YOUR CODE BASE IS UP TO DATE TO THE ONE IN DEV*_  
_its always good practice to deal with these conflicts locally before merging into dev_  
_There are 2 ways that we can update our local and remote branch so resolve conflicts before doing a PR._  
_*if your local dev is up to date*_  
_1. git merge:_  
  
**git checkout <your branch>**  
**git merge dev (merging dev into <your branch>)**  
  
_deal with conflicts_  
_it is now up to date with your changes_  
_save file_  
**git add <fileNames> (adding the resolved conflict files)**  
**git status (to check that our files are added to the commit)**  
**git commit -m "message" (this will prepare the commit with the files we have added above)**  
**git push (this will push the commit prepared to the remote/origin branch)**  


_2. git rebase:_  
_if its last commit or if clean just go below_  
**git add <files that you want included>**  
**git commit -m "message"**  

_*if your local dev is up to date*_  
  
**git rebase -i origin/dev**  
_if in a panic during a rebase:_  
**git rebase --abort**  
  
_do this if auto gen files suck:_  
**git stash**  
_main commit will be pick, then the rest will be squash._  
_you will have you squash all the commits you want to include!!!_  
_we can ignore commit but I dont think you will run into that situation_  
_if any conflicts arise then you will have to sort them out, save the file then do_  
  
**git rebase --continue**  
  
_once all the conflict are resolved with git merge or git rebase_  
  
**git status (make sure our commit is ready, if you rebased it will say your branches are diverged)**  
**git push (force git merge) or git push --force (for git rebase)**  
  
_once you are ready make a pr and review the changes on github_  


