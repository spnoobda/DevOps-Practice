This file will be updated whenever a new git command will be learnt

==================
SETUP and CONFIG
==================

sudo apt install git : Installs git in linux systems

git --version        : Checks the version of git installed

git init             : Initialises any directory created locally as git repo

git clone <https link> : Clones the remote repositories into local (Used for bringing all remote repos to local)

git remote -v : shows the origin point (http/ssh/pat)

git remote set-url origin <ssh link> : sets the origin to ssh (helps to create ssh connection)


================
BASIC WORKFLOW
================

git add <filename>  : Stages a file (From untracked to staging)

git commit -m "message" : Commits all the files which were staged (From staging to tracked)

git restore : 

git checkout -b <branch name> : creates a new branch

git checkout <branch name> : switches to new branch

git switch <branch name> : switches to new branch (modern approach, with only one purpose) 

git push origin main : pushes the commits to remote repo

git pull origin main : pulls the remote repo files to local and merges any changes into your current branch (git fetch + git merge)

git fetch : downloads changes from the remote repository without altering your local working files

 
================
VIEWING CHANGES
================

git branch : shows the branches and the branch we are in

git status : shows uncommitted changes in staging area

git log : shows commit history

