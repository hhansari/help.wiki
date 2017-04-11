## Git Configuration    

#### System Configuration:    
    Config file path: /etc/gitconfig  or my program files/Git/etc/gitconfig
`git config --system user.name "Your Name"`    
`git config --system user.email "YourEmail@example.Com"`    

#### User Configuration:    
    Config file path: ~/gitconfig  or $HOME/.gitconfig 
`git config --global user.name "Your Name"`    
`git config --global user.email "YourEmail@example.Com"`     
`git config --List`    

#### Project Configuration:

Config file path:my_project/.git/config

#### Some Configuration:
`git config --global core.editor "Editor Name"`    
`git config --global color.ui true`

![unix](http://s9.picofile.com/file/8291376800/46.png)    

You can see your configuration     
`cat ~/.gitconfig`     
## Git commands     
##### Help     
read about a specific subcommand or concept.     
`git help <command>` or `git help <concept>`    
##### Initialize    
Create an empty Git repository or reinitialize an existing one.     
`git init`     
##### First Commit            
In file directory, You can add files using      
`git add <file_name>`      
after that         
`git commit -m "Your commit message"`    
##### Log        
Shows the commit logs.     
`git log`     
###### Some of Log Options       
Shows the commit logs and diff.     
`git log -p`     

Limit the number of commits to output.         
`git log -n<number>`     
         
Show commits more recent than a specific date.     
`git log --since=<date>`     
        
Show commits older than a specific date.      
`git log --until=<date>`
         
Limit the commits output to ones with author.       
`git log --author=<author_name>`      
        
Limit the commits output to ones with log message that matches the specified pattern.        
`git log --grep=<pattern>`       

Show commits in one lines.    
`git log --oneline`      

Show commits between two othre commits in one lines.     
`git log SHA-1..SHA-1 --oneline`      

Draw a text-based graphical representation of the commit history.     
`git log --graph`

##### Diff      
Show changes between commits, commit and working tree.       
`git diff`      
       
###### Some of Diff Options      
Show colored diff.        
`git diff --color-words`      

Show changes between commit and stage index.       
`git diff --staged`        

Diff between two branch.    
`git diff <branch_name1>..<branch_name2>`    

      
##### Remove file      
Remove files from the working directory.     
`git rm <file_name>`     
after that     
`git commit -m "Your commit message"`     
     
##### Rename file     
Move or rename a file, a directory.    
`git mv <file_name>`     
after that    
`git commit -m "Your commit message"`     
    
##### Checkout    
Restore working tree files.    
`git checkout -- <file name>`    

Reset or revert a specific file.      
`git checkout SHA-1 -- <file_name>`     

##### Reset    
Reset current HEAD to the specified state.    
`git reset HEAD <file_name>`     
       
Does not touch the index file or the working tree at all (but resets the head to <commit>, just like all modes do)     
`git reset --soft SAH-1`     

 Resets the index but not the working tree (i.e., the files are preserved but not marked for commit) and reports has not been updated. This is the default action.        
`git reset --mixed SAH-1`       

Resets the index and working tree. Any changes to tracked files in the working tree since <commit> are discarded.       
`git reset --hard SAH-1`      

##### Commit --amend     
Replace the tip of the current branch by creating a new commit.     
`git commit --amend -m "Your commit message"`      
     
##### Revert     
Revert some existing commits.    
`git revert SHA-1`    
        
##### Clean      
Remove untracked files from the working tree.      
`git clean -f`     

##### Ls-tree     
List the contents of a tree object.    
`git ls-tree <branch_name/Folder>`      

##### Show     
Show various types of objects.     
`git show SHA-1`     

##### Branch    
List, create, or delete branches.    
`git branch`     

Create new branche.    
`git branch <branch_name>`    

Switch to another branch.    
`git checkout <branch_name>`     

Create and switch to new branch.    
`git checkout -b <branch_name>`    

Only list branches whose tips are reachable from the commit.       
`git branch --merged`     

Change branch name.    
`git branch -m <old_name> <new_name>`      

Remove branch.    
`git branch -d <branch_name>`    

Tracking branch.     
`git branch --track <alias>/<branch_name>`     

##### Merge     
Join two or more development histories together.      
`git merge <branch_name>`     

##### Stash     
Stash the changes in a dirty working directory away.    
`git stash save "Your stash message"`     

Stash list.    
`git stash list`    

Show in stash.    
`git stash show -p <stash_name>`    

Remove a single stashed state from the stash list and apply it top of the current working tree state.      
`git stash pop <stash_name>`     

Apply Like pop, but do not remove the state from the stash list.     
`git stash apply <stash_name>`      

 Remove all the stashed states.     
`git stash clear`       

Remove a single stashed state from the stash list.      
`git stash drop`       

##### Remote     
Show remotes.     
`git remote`      

Add remote repository.     
`git remote add <alias> <URL>`     

Remove remote.     
`git remote rm <alias>`     

##### Clone     
Clone a repository into a new directory.     
`git clone <URL> <branch_name>`         

##### Push      
Update remote refs along.     
`git push`     

Delete remote branch.     
`git push <alis> --delete <remote_branche_name>`     

