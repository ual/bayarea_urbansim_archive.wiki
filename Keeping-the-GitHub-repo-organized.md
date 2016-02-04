### General strategies

* the UAL `master` branch is kept even with the UDST `master` branch
* the UAL `arb` branch is the central branch for this project
* work in progress should go into new branches, and when complete merged into the `arb` branch

It's a bad idea for more than one person to be working on a particular branch at the same time. It's easy to cause commit conflicts because of dependencies across files, and ANY simultaneous changes to an ipython notebook will cause commit conflicts. 

Sam has been keeping all the project-specific work files in the `arb_notebooks` folder to keep them separate from the UDST team's files. Maybe we should have one folder for each of our work, since the notebooks don't merge well anyway?

### To do

* Right now the `README.md` files for most of the working branches are unchanged from the master branch. We should start adding a section at the top specifying the purpose of the branch, how it differs from the master, and who's in charge.