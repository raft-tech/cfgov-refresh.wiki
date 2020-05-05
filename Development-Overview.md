The world is moving fast.  We develop our apps with well-established technologies that recognize the future is now.  All of our applications are integrated with the best practices in the following areas:
* Fast Loading
* Mobile Ready
* Tracking enabled
* SEO
* Strong Security
* Progressive Web Apps




Process:  This is our current development process 

 

 

We have a fork of cfgov-refresh located inGithub:  https://github.com/raft-tech/cfgov-refresh and create separate branches for each feature 

Each developer has a cloned version of the above repo to work on. 

Our current Pull Requests are made to the above repo with internal development review and acceptance. 

Once we have a feature developed and perform a successful internal review/acceptance, we will create a PR to cfpb/cfgov-refresh (one branch for each tool we develop) and tag relevant folks to do a code review.  

Once the development of a tool is completely done, we will open a PR to merge cfpb/cfgov-refresh (tool branch) into cfpb/cfgov-refresh (master) branch 

We currently have a staging version hosted on Heroku in order to receive internal feedback. 

Once we have access to Mattermost to provision cfgov-refresh servers to deploy a branch, we will deploy a development branch to cfgov-refresh servers by following the guidance described in this page: https://github.cfpb.gov/CFGOV/platform/wiki/Feature-branch-deployments-to-dev-servers 

Questions:  

Is there an alternate CFPB internal area where we can host a staging site for Raft’s own internal review? 

At what point should we request code reviews? 

