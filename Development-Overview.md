Raft recognizes that the world is moving fast and so does technology.  As part of our core principles, we choose tools that are well-established and a good value to CFPB.  We worked with their Design and Development team to understand the nuances of their infrastructure and select tools that would integrate easily into their existing systems.  All tools we recommended were those that would allow the Money Tools to be developed with the following six characteristics:
1. Fast loading
2. Mobile ready
3. Tracking enabled
4. SEO friendly
5. Strong security
6. Progressive web apps

After several knowledge transfer meetings with both development teams, we developed the following overview diagram to help our team understand the complexities of their architecture.  Below the diagram, is an overview description of the workflow between the CFPB and Raft.  More technical notes are available here.

### Infrastructure Diagram:

![Screen Shot 2020-05-05 at 2 15 56 PM](https://user-images.githubusercontent.com/34319929/81100770-19cbf380-8edb-11ea-872c-f3faae959864.png)


### Development Process Narrative

* Raft has created a fork of the CFPB main cfgov-refresh (now referred to as the Upstream).  This fork is located in Github at [Upstream](https://github.com/raft-tech/cfgov-refresh).
* A main feature branch on the Raft fork that will be used for the first Money Tool has been created and it is called 'M and create separate branches for each feature 

Each developer has a cloned version of the above repo to work on. 

Our current Pull Requests are made to the above repo with internal development review and acceptance. 

Once we have a feature developed and perform a successful internal review/acceptance, we will create a PR to cfpb/cfgov-refresh (one branch for each tool we develop) and tag relevant folks to do a code review.  

Once the development of a tool is completely done, we will open a PR to merge cfpb/cfgov-refresh (tool branch) into cfpb/cfgov-refresh (master) branch 

We currently have a staging version hosted on Heroku in order to receive internal feedback. 

Once we have access to Mattermost to provision cfgov-refresh servers to deploy a branch, we will deploy a development branch to cfgov-refresh servers by following the guidance described in this page: https://github.cfpb.gov/CFGOV/platform/wiki/Feature-branch-deployments-to-dev-servers 

Questions:  

Is there an alternate CFPB internal area where we can host a staging site for Raft’s own internal review? 

At what point should we request code reviews? 

