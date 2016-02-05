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

# See what's been edited locally since the last time you committed changes:
git status

# You need to explicitly add new/changed files to the list of what's being tracked
# before committing them; "git status" gives the commands for that

# Commit changes:
git commit -m "Commit message"

# If you don't supply a message, Git will throw you into Vim!

# Send local changes to Github (after they've been committed):
git push
```