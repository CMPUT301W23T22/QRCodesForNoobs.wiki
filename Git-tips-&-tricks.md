# Repo Structure
![image](https://user-images.githubusercontent.com/55634251/218243044-748ff862-4a43-443c-9c5b-da7a96090d08.png)

# GITHUB CHEATSHEET
**DO NOT BE SHY TO ASK QUESTION, GIT IS SCARY AT FIRST BUT FRIENDLY AFTER AWHILE** 

**BEFORE CREATING A PR MAKE SURE YOUR BRANCH IS MERGED WITH THE MOST UP-TO-DATE DEV**
> git fetch --all  
> git merge origin/dev  
> (resolve conflict if exist, if there are any you will have to commit these changes before creating the pr)     


**updating remote/origin pointers:**

> git fetch --all (this will only update the remote/origin pointers your code will not changed)

**updating local dev:**     	

> git checkout dev (going into your local dev branch)  
> git pull (updating your local dev with the remote/origin dev)  
  
**if you want to push local changes to your remote/origin branch:**  

**This should happen if you are in your own branch**  
**if you are not in your branch then do a:**  
  
> git checkout {your branch} (to go into your branch)  
> git status (to check what modifications were made)  
> git add {fileNames} (adding the file we want to include in the commit)  
> git status (to check that our files are added to the commit)  
> git commit -m "message" (this will prepare the commit with the files we have added above)  
> git push (this will push the commit prepared to the remote/origin branch)  
  
**ALWAYS MAKE SURE YOUR CODE BASE IS UP TO DATE TO THE ONE IN DEV** 
**its always good practice to deal with these conflicts locally before merging into dev**  
**There are 2 ways that we can update our local and remote branch so resolve conflicts before doing a PR**  
**if your local dev is up to date**  
_1. git merge:_  
  
> git checkout {your branch}  
> git merge dev (merging dev into {your branch})  
  
**deal with conflicts**
**it is now up to date with your changes**  
**save file**  
> git add {fileNames} (adding the resolved conflict files)  
> git status (to check that our files are added to the commit)  
> git commit -m "message" (this will prepare the commit with the files we have added above)  
> git push (this will push the commit prepared to the remote/origin branch)  

**once you are ready make a pr and review the changes on github** 

_**2. git rebase:**_  
**only if you have another commit to add else just continue to rebase**  
> git add {files that you want included}  
> git commit -m "message"

**if your local dev is up to date** 
> git fetch --all (double checking origin is updated)  
> git rebase -i origin/dev  
**if in a panic during a rebase:**  
> git rebase --abort  
  
**do this if auto gen files suck:**   
> git stash  
  
**then redo the git rebase**  
**main commit will be pick, then the rest will be squash.**  
**you will have you squash all the commits you want to include!!!**  
**we can ignore commit but I dont think you will run into that situation**  
**if any conflicts arise then you will have to sort them out, save the file then do**  
  
> git rebase --continue  
  
**once all the conflict are resolved with git merge or git rebase**  
  
> git status (make sure our commit is ready, if you rebased it will say your branches are diverged)     
> git push --force (only for git rebase)    
  
**once you are ready make a pr and review the changes on github**    


