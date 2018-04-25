**To make a new branch off of the current branch you're on**
1. git branch <new_branch_name>; **_git checkout <new_branch_name>_** Or
2. **_git checkout -b <new_branch_name>_** (This command combines both commands in option 1)
***
**To see what files are modified, newly added or deleted**
1. **_git status_**
2. In particular directory: **_git status -- \<directory\>_**
***
**To merge another_branch into your_dev_branch**
1. Go to your_dev_branch if not already on it: **_git checkout <your_dev_branch>_**
2. If you're using local another_branch: **_git merge <another_branch>_**
3. If you're using remote another_branch: **_git fetch --all_**; **_git merge origin/<another_branch>_**
***
**Typical git commit process**
1. To see the list of modified/changed/deleted files: **_git status_**, as described above
2. To verify the changes in a file: **_git diff <file_name>_** or **_git difftool <file_name>_**, if difftool is already set up
3. To stage a file: **_git add <file_name>_**
4. If you want to unstage the staged file: **_git reset <file_name>_**
5. To commit all of the staged files: **_git commit -m "your comment"_**
6. To upload the commit(s) to remote: **_git push origin <your_branch_name>_**

How to set up git difftool:
**_git config --global diff.tool <difftool_executable>_** (e.g. In linux: **_git config --global diff.tool meld_**)
***
**Commit history**
1. Simplest: **_git log_**
2. To see the file change list per commit: **_git log --name-status_** (A: added, M: modified, D: deleted) or **_git log --summary_**
3. To see the commit history in a particular directory: **_git log -- \<directory\>_**
4. To see the a particular file's change log: **_git log -p <file_path>_**
***
**To temporarily store away and recover the file(s) you're working on**
1. To store away: **_git stash_** or with message: **_git stash save "your message"_**
2. To see list of the stashed files: **_git stash list_**
3. To recover the stored-away file(s) from the top of the list: **_git stash pop_**
4. To pop a particular index: **_git stash pop stash@{<index>}_** (e.g. **_git stash pop stash@{2}_**)

NOTE that stash list is a stack (First In Last Out)
***
**To go back to an old commit**
1. get commit id from **_git log_**
2. **_git checkout <commit_id>_**
3. when done: **_git checkout <branch_you_were_on>_**
***
**To compare changes**
1. particular file between 2 commits: **_git diff[tool] <older_commit_id>..<newer_commit_id> <file_path>_**
2. particular file between 2 branches: **_git diff[tool] <branch> <another_branch> -- \<file path\>_**
3. summary of differences between 2 branches: **_git diff --name-status <branch>..<another_branch>_**
***
