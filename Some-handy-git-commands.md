```sh

# Clone a repository from Github:
git clone https://github.com/ual/bayarea_urbansim
cd bayarea_urbansim

# In local copy of repo, the behind-the-scenes git stuff is stored in .git/

# To look at basic settings:
cat .git/config

# The local copy is linked to other repositories via "remotes"
# The remote called "origin" tracks the repo on Github
# Commands like push and pull will default to the origin remote

# If the Github repo has been forked from somewhere, you can set that up as another
# remote, which is customarily called "upstream" but could be called anything

# Add a remote:
git remote add upstream https://github.com/udst/bayarea_urbansim

# To bring in changes from the master branch of the upstream repository:
git fetch upstream
git checkout master
git rebase upstream/master

# Send these changes up to the Github fork that you're tracking ("origin"):
git push

# Can do the same thing to bring master changes to a branch:
git checkout arb
git rebase master
git push

# Use "merge" to bring in changes without keeping any of the history, for example if
# there are two branches being worked on in parallel with conflicting histories:
git checkout arb-sam
git merge arb-paul

# If there are merge conflicts, Git will automatically mark up the affected files with 
# banners showing you the two alternatives; just open the file and clean it up

# After resolving the conflicts you need to commit them:
git commit -m "Resolved merge conflicts"

# With ipython notebooks it's easier to just choose one file or the other; the Git 
# warning gives you the commands to do that

# If there are local changes you don't want to deal with yet:
git stash
<rebase or merge or whatever>
git stash pop

# See all local branches, and remote branches:
git branch
git branch -a

# See what's been edited locally since the last time you committed changes
# (note that this does NOT tell you whether things have changed in the remote repo):
git status

# Pull changes from the remote repository:
git pull

# You need to explicitly add new/changed files to the list of what's being tracked
# before committing them; "git status" gives the commands for that

# Commit changes:
git commit -m "Commit message"

# If you don't supply a message, Git will throw you into Vim!

# Send local changes to Github (after they've been committed):
git push

# If not keeping any local changes, and just want to update from Github:
git fetch origin
git reset --hard origin/master

# See local branches and remote branches
git branch
git branch -a

# Merge changes from another branch into the checked out branch:
git merge <branch>

# Edit last commit message (ideally before pushing any changes to Github):
git commit --amend -m "new message"

# View activity log of commits, pulls, resets, etc:
git reflog
git log  # for more details

# Roll back commits:
git reset --hard <commit_hash>  # get the hash from reflog
git reset --hard HEAD~10  # 10 commits

# Remove a commit from history, for example if you've accidentally uploaded a password:
git revert <commit_hash>  # where this is the one you want to get rid of

# Unstage files from pending commit, without losing changes:
git reset --soft HEAD

# When you're in conflict resolution state, can check out individual files:
git checkout --theirs <path/of/file>  # or --ours
git add <path/of/file>
git commit -m "Resolves merge conflicts"

# Best way to rename a directory:
git mv <old_name> <new_name>
git commit -m "Message"

# How to rename a branch:
git branch -m <old_branch> <new_branch>  # rename branch locally
git push origin :<old_branch>  # delete the old branch
git push --set-upstream origin <new_branch>  # push the new branch, set local branch to track new remote
# other people will have to update their local copies

# Clean up local repository after removing branches on Github:
git remote prune origin

```