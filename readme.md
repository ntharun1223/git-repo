1. git --version
2. git init -- initialize the folder.
3. git clone <http url> -- To clone repo from repository.
4. git status to check the status of the file.
5. To move the modified to statging stage. we use 
   git add --all or git add -A
6. git add . -- To stage all the files and files inside subfolders in current directories.
7. git add *  -- It stage all new/modified files but not deleted files.
8. To move changes from staging to local repository.
   git commit -m "<message>"
9. To revert the commit changes to staging state.
   git reset HEAD~
10. To delete a file and stage it at the same time.
    git rm <file name>
11. To unstage the get the deleted files also.
    git reset --hard
12. If we want to delete the file which has uncommited changes.
    We cannot delete it by just running git rm <filename> with error as files has some modified data.
    Instead, we need to use git rm -f <filename>. It will removed from unstaging area move to staging area
13. git rm <filename> --cached.  When a file has uncommited changes and try to remove the file, it will commits 
    the changes to local repository and shows it in untracked files and physical copy will not gets deleted.
    Here this works only on working directory  not in local repository.
14. git branch -- List of branches.
15. git branch <branch name> -- To create a branch
16. git checkout <branch name> -- Move to separate branch
17. git log --oneline --> To get all previous commits 
18. how to move from one commit to another commit.
    git checkout <commit_id>
19. To check diff btw to commits.
    git diff <cmt_id1> <cmt_id2>
git restore <dir_name>
git restore . -- entire repo
when we perform git add and need to restore the changes
git restore --staged .
git restore --staged filename
git stash - temporarily storing the data present in working directory.
git revert <cmt_id> - it will create a new commit instead of deleting the older commits when we wantmove back to older version.
git reset <cmt_id> -- it takes to the previos commit and deletes all commits in between.
