### Revert commit that reverts a original commit
	git switch main  
	git pull  
	git reset --hard origin/main
	git switch -c revert-1234567-restore-myfeaturebranch  
	git revert 1234567  
	git push -u origin  revert-1234567-restore-myfeaturebranch  

Note: there was a merge request for merging revert commit 1234567 into main - no need to do anything about it.  

### Merge remote main branch into local mylocal branch
    mylocal is the loca active branch
    git pull origin main
    
### Unstage files
    git restore --staged .

### Undo the latest commit that is not pushed to remote yet
    git reset HEAD~1 --soft

### Undo the latest commit that is pushed to remote 
	git reset HEAD~1 --soft
	#rollback the change
	git add .
	git commit -m "roll back the last commit"
	git push --force-with-lease
	
### Discard local changes to all unstaged files, permanently: 
    git restore *
    
### Checkout a new remote branch
    git fetch origin new_branch_name
    git checkout new_branch_name
    
### Clone a specific branch
    git clone -b branch_name repo_url

### Clone "local" branch to a specific folder (local)
    git clone https://github.com/oktadev/okta-angular-microfrontend-example.git -b local local
    
### How to check Git username and password
    git config --list
### To set your Git global username/email configuration:
    git config --global user.name "USER_NAME"
    git config --global user.email "MY_NAME@example.com"

### To change a specific local repo to a different user, before committing 
    git config user.name "ANOTHER_USERNAME"
    git config user.email "ANOTHER_USER@example.com"
	
### Show differences between two commits for a specific file
    git diff oldCommit..newCommit file
    
### compare two different files in two different revisions, like this:
    git diff <revision_1>:<file_1> <revision_2>:<file_2>

### Delete branch locally and remotely
    Delete branch locally
    git branch -d <branch_name>
    git branch -D <branch_name>

    The -d option is an alias for --delete
    The -D option is an alias for --delete --force
    
    Delete branch remotely
    git push -d origin <branchname>
    
### Rename master branch to main
    git branch -m master main
    git push -f origin main
    
### Roll back commits down towards a last known good commit - no merge
    Create a feature branch from main branch
    Check out the feature branch.
    git log
    Find the last_good_commit_id and the latest_commit_id
    git revert --no-edit last_good_commit_id..latest_commit_id
    git push -f
    Merge feature branch into main branch
    
### Roll back commits down towards a last known good commit - with merges
    Create a feature branch from main branch
    Check out the feature branch.
    git log
    Find the last_good_commit_id and the latest_commit_id
    git reset --hard last_good_commit_id
    git reset --soft latest_commit_id
    git commit -m "Some message."
    git push
    Merge feature branch into main branch
    
### Git ini file path
    git config --list --show-origin
### [ERROR] Invalid syntax in configuration ini file.
    git config --global core.hooksPath $HOME
    (.gitconfig file is created/updated in $HOME folder)
    or
    From SourceTree, select Commit Options - Bypass commit hooks
### Create stash
    git stash save -u <stash_name>
### Apply without deleting stash
    git stash apply
### Apply and delete stash
    git stash pop
    
### Discard changes to a local file
    git checkout filename
    
    For all unstaged files in current working directory use
    git restore .

    another option
    git stash save --keep-index --include-untracked
    
### Unstage a file
    git reset HEAD <file>

### Delete a local file and stage it
    git rm <file>
    
### Merge develop branch to main branch
    git checkout main
    git merge --no-ff develop
    git push

### Create new repo openshifttest:
    git init  
    git add README.md  
    git commit -m "first commit"  
    git branch -M main  
    git remote add origin https://github.com/dhui808/openshifttest.git  
    (create openshifttest on github.com, without .gitingore, README and license)
    git push -u origin main  

### How to clean all commit history?
    Delete .git from local file system  
    git init  
    git add .
    git commit -m "new commit"  
    git remote add origin https://github.com/dhui808/openshifttest.git  
    git push -uf origin main

### How how to remove specific commits from git history - caution
    git reset --hard HEAD~1
    git push origin main --force

### How to roll back "develop" branch to a specific tag "PRE_REL_1.1"?
    https://stackoverflow.com/questions/6872223/how-do-i-revert-master-branch-to-a-tag-in-git  
    git checkout develop  
    git reset --hard PRE_REL_1.1  
    git push --force origin develop  

### How to roll back "main" branch to a specific commit "4f6e03d"?
    git reset --hard 4f6e03d  
    git push --force origin main 
  
### How to switch git branch
    git checkout branch_name

### How to create new branch from the current branch and push it to remote?

    better way:
    git switch -c <new-branch>
    git add .
    git commit -m "message"
    git push -u origin <new_branch>
    
    another way:
    git checkout -b new_branch  
    git push -u origin new_branch  
    Note: unstaged local changes are not committed and pushed to the remote.  
    -u option links the local branch with the remote branch
    
### How to display the parent branches of the current branch?
    git log --decorate --simplify-by-decoration --oneline

### Roll back the most recent merge (not pushed)
    git reset --hard <commit_before_merge>
    
### Roll back a merge commit that's already pushed to remote branch?
    git reset --hard HEAD~1 
    git push origin main -f 
  
  Another approach from SourceTree:
  Right-click the previous commit where we want to go back to – > Reset feature/myfeature to this commit

### How to revert a commit pushed to the remote repo?
    git log  
    git revert 29ce4c1  
	(To revert the most recent commit, can use git revert HEAD)
    git push
 
### How to delete a local branch?
    git branch -d <branch_name>
    
### git pull does not pull the latest updates
    git fetch origin develop
    git reset --hard FETCH_HEAD

### git [ERROR] Invalid syntax in configuration ini file
    Try commiting with the -n (--no-verify) flags
    
### fatal: unable to access 'https://github.com/myid/myrepo/': SSL certificate problem: self signed certificate in certificate chain
    Intermittent. Go to the parent folder. git pull works without the above error
    
### find all files user modified since 4 months ago:
    git log --since="4 months ago" --name-only --author="user002" --pretty=format: | sort | uniq

### Rebase (instead of merge)
git checkout myfeaturebranch  
git rebase main  
git pull  
git push  

### Rebase error
Manually resolve conflicts  
git add <modified_files_with conflicts>  
git rebase --continue  
git pull  

Resolve any conflicts after git pull.  
When marking conflicting file as resolved, "Yours" means your local, while "Theirs" means the remote.  

git add <modified_files_with conflicts>  
Use git commit to conclude merge:  
git commit -m "My rerebase"
git push  

### Git push - Access denied
In organization environment, this could be passoword expired.  
When challenged with username and password, one can enter SSH access token as password.  

