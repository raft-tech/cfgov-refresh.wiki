# Creating a local development environment
  * When you receive your cfpb laptop


  * Use the Quickstart instructions

# Developing a mainline development branch and first feature branch
  * __git checkout master__ _to make sure you are starting at the correct place_
  * __git pull__    _to bring down any of the latest changes or migrations on the db that may have been pulled down from cfpb_
  * __git branch -b NAME_OF_MAINLINE_DEVELOPMENT_BRANCH__ _create the mainline development branch - you should now be ON the mainline development branch_
  * __git push -u origin NAME_OF_MAINLINE_DEVELOPMENT_BRANCH__ _creates the branch on github_
  * __git branch -b NAME_OF_NEW_FEATURE_BRANCH__ _creates the feature branch you will work on