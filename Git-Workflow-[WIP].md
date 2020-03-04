### Creating a local development environment
  * When you receive your cfpb laptop


  * Use the Quickstart instructions

### Developing a mainline development branch and first feature branch
  * __git checkout master__ _to make sure you are starting at the correct place_
  * __git pull__    _to bring down any of the latest changes or migrations on the db that may have been pulled down from cfpb_
  * __git branch -b MAINLINE_DEV_BRANCH__ _creates the mainline development branch - you should now be ON the mainline development branch_
  * __git push -u origin MAINLINE_DEV_BRANCH__ _creates the branch on github and establishes tracking with the github branch of the same name_
  * __git branch -b FEATURE_BRANCH__ _creates the feature branch you will work on and moves you to that branch_

### Integrating your branch into the Raft cfgov-refresh repo
 * After you have completed some work on your feature branch, add, commit and push to the github feature branch.
 * Submit a PR request from your feature-branch to the mainline development branch that has been created.
 * Get reviews, resolve conflicts and address comments.
 * When the lead reviewer approves the PR, they will complete the merge, *delete the branch on Github- are we doing this???* and let you know.
 * On the local side:
  * __git checkout MAINLINE_DEV_BRANCH && git pull__ _receives the latest changes from MAINLINE_DEV_BRANCH_
  * __git branch -D FEATURE_BRANCH__ Delete your local branch (**are we/should we be doing this??**)

### Integrating the MAINLINE_DEV_BRANCH into cfpb cfgov-refresh repo
????


