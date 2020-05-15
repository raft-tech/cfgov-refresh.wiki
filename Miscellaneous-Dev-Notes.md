Random Notes 

 

 Identifiers and Credentials 

 staging website is:  https://cfgov-refresh-staging.herokuapp.com/ 

   id: cfpb 

   password: staging123 

 original prototype website:  http://cft-initial.surge.sh/ 

 

 Summary 

 

 PR's go to `develop` branch 

 `develop` merges into `staging` 

 `staging` goes up to Heroku staging site 

 PR's for HSI and CFPB come from `develop` branch 

 

 Developing a Feature 

 

 `git checkout develop && git pull` 

 `git checkout -b feature/my-feature-name` 

 Write your code, commit, and push 

 Submit Pull Request on GitHub: make sure your base branch (destination) is `develop` 

 Get a review and approval 

 Once approved, merge your PR 

Delete branch 

 Local: `git checkout develop && git pull` to receive the latest develop branch 

 

 Deploying a Feature to Staging 

 Follow process for developing a feature above then, on local 

 `git checkout staging` 

 `git merge develop` 

 `git push origin staging` 

 `git push heroku staging:master` 

 

 

Git merge is partially a commitgit  

 

 

Mgreen added this to git on 1/14/2020 

This adds a gulp task specifically for compiling the money tools apps we're working on. It can be run like this: 

 

gulp scripts:moneytools 

If you pass the --watch flag to the task, it will remain running and recompile whenever a file that is part of the Webpack bundle changes (e.g. anything that you import in the React app, whether it's a script, stylesheet, or whatever else): 

 

gulp scripts:moneytools --watch 

The only caveat here is that this runs instead of frontend.sh, and we will need to manually run the other tasks that that script runs (since they're run much less frequently). If you change an image, for example, you'd need to run gulp images in a different terminal tab. 

./frontend.sh 

Gulp run build 

 

gulp scripts:moneytools 

 

gulp scripts:costofcredittol 

 

 

gulp styles:apps 

gul 

 

mkvirtualenv --python=python2.7 cfgov-refresh 

 

Git push prototype mm/mmc-prototype:master 