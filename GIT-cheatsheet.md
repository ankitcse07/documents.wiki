####diff command
* **git diff**  
  Above shows differences not yet staged to commit, i.e command compares what is in your working directory to what is in your staging area  
* **git diff --staged/--cached**  
  Above show differences between what change has been staged to the last commit. staged/cached are synonyms
* **git difftool**  
  Above will open respective gui to show the diff 

It’s important to note that **git diff** by itself doesn’t show all changes made since your last commit – only changes that are still unstaged. This can be confusing, because if you’ve staged all of your changes, git diff will give you
no output.

####commit command
* **git commit**  
Commit changes in staged area. This will only commit files which have been staged via add command
* **git commit -a**  
Git automatically stage all tracked file having changes before doing the commit. So explicit add command is not needed for all tracked files having changes. Untracked files still needs to be added to staging area.

###rm command  
* **git rm \<file name or reg expression\>**  
Removes the file from the working area, stages the file removal. On next commit, file(s) will no longer be tracked by git. In case file has been modified and staged and then rm command is invoked, git will error saying file already added to index, add **-f** option to stage the removal.   
* **git rm --cached \<file name or regex\>**  
Only difference from above command is this doesn't removes the file(s) from working directory

 % **git rm \*~**  
  Above rm all the files ending with ~. Note the backslash(\). This is necessary because Git does its own filename expansion in addition to your shell’s filename expansion.  

###mv command
* **git mv \<original name\> \<new name\>**  
Above command will rename the tracked file in git to new filename. 

###log command
* **git log**  
Prints commits made in repo in reverse chronological order providing info for SHA-1 checksum, author's name, email, commit message, date written  
* **git log -p** 
Prints difference introduced in each commit apart from information printed in above command  
Bunch of options are provided for log command. Please refer to git manual for more information  
* **git log -p -2**  
Restrict printing information in last 2 commits  
* **git log --since=2.weeks**
Prints information for commits in last 2 weeks. Timing options can be very useful, this also accepts the --until option, you can also specify a particular date too  
* **git log --author="author name"**  
Lets you search for commits done by specific author
* **git log --grep="keywords"**  
Let you search for keywords in commit messages 
* **git log -S\<string\>**  
-S option lets takes string and lists only those commits which resulted in adding/deleting the string from the code. For e.g if you want to determine whether a particular function has been added/deleted from code, then this option can be very helpful  
* % git log --pretty="%h - %s" --since="2008-10-01" --before="2015-11-06"  
  Above command will print SHA-1 checksum and subject for all commits between the dates specified
![Git log example](https://github.com/ankitcse07/documents/blob/master/doc_images/gitlog.JPG)

###Amending last commit  
* **git commit --amend**  
In case you commit too early, forgot some file to be added, or mess your commit message, you can amend the last commit by above command. This command will alter last commit with respective files or message. If you run log command, you can see that last commit has been **replaced** by amended one. You end up with a single commit – the second commit replaces the results of the first.

###Unstaging a Staged file
* **git reset HEAD \<filename\>**  
Above command will unstage the staged file and put it into unstaged modified category. Note that contents of modified file will not be affected, only it would be removed from staged area 

###Unmodifying a modified file  
* **git checkout -- \<filename\>**  
You can only revert back changes in modified file which is unstaged. If it is staged file, first unstage it via reset command and invoked above command on unstaged file. This will revert back changes in the file specified and copy the last committed file from repository

###remote command
* **git remote -v**  
Above command list all the URLS that git has stored for the shortname to be used when reading and writing to that store 
* **git remote add \<shortname\> \<remote repository url\>**  
Above command will add shortname as alias name for remote repository url  
* **git remote rename \<shortname\> \<new shortname\>**  
Above can be used to rename shorname for remote urls  
* **git remote rm \<shortname\>**  
Use above command to delete the shortname  

###tag command
* **git tag**  
List all tags in the alphabetical order  
* **git tag -l "regex expression"**  
Above will search for tags matched by regex provided  
* **git tag -a \<tag name\>**  
Above will create a annotated tag with the tag name specified. Annotated tags store lots of information apart from checksum of last commit, like author name etc. Skipping -a will put the lightweight tag, just storing checksum information. Doing **git show <tag name>** will show which commit has been tagged by specified name. For annotated tags git show command will also show information on author which added the tag. This information is missing for lightweight tags. 
* **git tag -a \<tag name\> <commit checksum>** 
Above will put a tag on the commit specified by checksum. So one can add tags on the older commits
* **git push origin --tags**  
Above will push all the user tags to remote server, if they were not already there. By default **git push** doesn't push user tags to remote server. User has to explicitly do so. User can also push specific tag by mentioning tag name instead of --tags option

###Checking out the tags  
One can't really checkout the tags. If you want to put a version of your repository in your working directory that looks like a specific tag, you have to create a new branch at a specific tag with following command  
**git checkout -b [branchname] [tagname]**  

###Creating alias for commands
User can create alias for different commands 
**git config --global alias.unstage 'reset HEAD --'**  
Above will create alias unstage to unstage files. Further user can use command **git unstage \<filename\>** to unstage any file. Git simply replaces the alias name with whatever command user has provided during configuration  

###Branching
* **git branch \<branch name\>**  
Above will create new branch from the last commit as reference point. This will not switch current branch  
* **git checkout \<branch name\>**  
Above will switch the current branch to the name specified  
* **git checkout -b \<branch name\>**  
Above command is combination of first 2 commands 
* **git log --oneline --decorate --graph --all**  
Above command will print the whole graph tree for all branches 

![Git Branch graph](https://github.com/ankitcse07/documents/blob/master/doc_images/GitLogBranchGraph.JPG)

* **git merge \<branch name\>**   
Above will merge branch specified to the current branch to which head is pointing 
* **git branch -d \<branch name\>**  
Delete the branch specified  

###Fetching
* **git fetch \<remote name\>**  
Above will fetch the data from remote server. This will only fetch data and doesn't automatically merge into local repository. i.e this will move the head of origin in local repository to updated data. In order to get the changes in local repository user has explicitly invoke **git merge origin/master** to get master branch remote changes in local master branch. git pull command automatically does both fetch + merge at the same time
* **git checkout -b \<user defined-branch-name\> \<remote branch name\>**  
Above will checkout a branch in local repository from remote server branch specified as second argument e.g
   **git checkout -b v1.2 origin/1.2**  
* **git branch -vv**  
Above command will list what tracking branches you have set up. This will list local branches with more information like which remote branch is being associated to etc  
![Git Branch graph](https://github.com/ankitcse07/documents/blob/master/doc_images/GitBranchVV.JPG)

###Pulling
* **git pull** 
Above command is combination of fetch command followed by git merge. Git pull will look up what server and branch your current branch is tracking, fetch from that server and then try to merge from that remote branch to your current branch 

###Delete Remote branch
* **git push origin --delete serverfix**  
Above command will delete the remote branch serverfix

###Using Rebase to integrate changes from one branch to another  
Consider for example, user wants to integrate changes from **experiment** branch to **master** branch. Following set of commands will do the same using re-basing:    
**git checkout experiment**    
**git rebase master**      
Above two commands will take the change from current branch **experiment** and replay them over master, reset the current branch experiment to the same commit as the master and finally applying each change in turn   
**git checkout master**  
**git merge experiment**  
Further last 2 commands, will simply fast-forward current HEAD pointer of master to experiment one.   
Rebasing keeps the merge history intact. If you examine log of rebased branced, it would provide you a linear history. 

###Getting difference introduced by new topic branch comparing from master
* **git diff master...topic_branch**  
Above command will give difference from your last commit in topic_branch with its common ancestor with master. So this will show changes caused by topic branch if you merge this with master branch   

##Setting up Central Shared Repository Workflow  
Recently I faced a issue of creating a shared central repository which is cloned from a open source project. Following are the some problems faced by me and I am pretty sure this workflow is quite common. After lots of googling around I finally found solutions to these problems 

As we want to setup shared repository so it should be bare repository. Creating bare repository for new projects is quite simple and can be done by following set of commands command  
           **mkdir project**   
           **git init --bare --shared=group**   
Last command will create a bare repository providing group permissions to commit. Above command will appropriately create internal git directories with appropriate write definitions. 
Problem that I faced is as I cloned from public repository so I already have pre-existing project tracked by git. Converting this to bare is simple as we can simply give --bare options while cloning, however setting up this as shared repository is difficult as then we have to worry about permissions associated with each directory. You can google around and will find solutions which try to change permissions of individual directories explicitly but I don't find this as clean solution:  
+ **Bad solution**  
         git clone **--bare** git://github.com/username/example.git  
         chgrp -R foo example    **# set the group**  
         chmod -R g+rw example   **# allow the group to read/write**  
         chmod g+s \`find repodir -type d\`  **# new files get group id of directory**  
         cd example; git config core.sharedRepository true   

Above solution will work but involves playing around with permissions with each directory. Another solution although still bad is to set **umask 2** prior to cloning bare repository  
   + **Still Not a good solution**   
       umask 2  
       git clone --bare git://github.com/username/example.git  
       cd example; git config core.sharedRepository true  

Above solution will also work but still user is trying to mess with default umask settings. 

**Best solution**  
After many hit and trials and googling around, I came up with following solution to setup shared central repository without need to tweak directory permissions and still maintaining the git history:   
   1. Create a bare empty shared repository   
       **mkdir example.git; cd example.git**    
       **git init --bare --shared=group**    

   2.  Clone the same empty repository somewhere else  
       **mkdir fetch_pubrepo; cd fetch_pubrepo**    
       **git clone <path to>/example.git**     
      
   3.  Commit and push a dummy file to create root of the tree   
       **cd example**    
       **git add description  #Create dummy description file**  
       **git commit -m "Initial commit for repository"**  
       **git push origin master**   

   4.  Add upstream remote url for public repository in local repo and fetch public data 
       **git remote add upstream git://github.com/username/example.git**   
       **git fetch upstream**   

   5.  Determine all branches in remote public repository   
       + git branch -a   
          \* master  
          remotes/origin/HEAD ->origin/master  
          remotes/origin/master  
          remotes/upstream/master  
          remotes/upstream/dev_br  

      Above command lists 1 more branch dev-br apart from master in upstream public repo. So create new branch
      dev_br in local repository and push the same in your central shared repository

   6.  Create all branches in upstream in local repo and push them in central shared repo
       git checkout -b dev_br  
       git push origin dev_br  

       Above step will make sure that we have all empty branches starting from same dummy tip. Now further the   
       fetched data from public repository can be merged in corresponding branches 

   7. Merge upstream fetched branches in corresponding local branches and push into central private shared repo:  
      git checkout master  
      git merge upstream/master master   
      git push origin master  

      git checkout dev_br  
      git merge upstream/dev_br dev_br  
      git push origin dev_br  

Now your central shared private repository is ready with all history intact of public repository and anyone belonging to user group can push into this repository. Although task is length but non-hacky. 

###Setting default branch in central repository
Assume that you don't want people to work in master branch but explicitly created **rel_br** for people to work. Now when anyone will clone above repository master branch by default will be checked out. If you want **rel_br** to be checked out by default, you can do the same by following command in bare central repo:  
     **git symbolic-ref HEAD refs/head/rel_br** 

Above command will change the HEAD pointer to rel_br in bare repository itself and now when any user clones this repository, rel_br will be checkout by default

   
      

     