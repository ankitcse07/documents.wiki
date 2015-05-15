####Understanding diff command
* **git diff**  
  Above shows differences not yet staged to commit, i.e command compares what is in your working directory to what is in your staging area  
* **git diff --staged/--cached**  
  Above show differences between what change has been staged to the last commit. staged/cached are synonyms
* **git difftool  **
  Above will open respective gui to show the diff 

It’s important to note that **git diff** by itself doesn’t show all changes made since your last commit – only changes that are still unstaged. This can be confusing, because if you’ve staged all of your changes, git diff will give you
no output.