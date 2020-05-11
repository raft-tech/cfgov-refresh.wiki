Raft engages in small development teams that have a critical need to manage the code base.  We use a distributed version control system (DVCS) which creates the proper workflows and a cohesive development process for multi-developer teams.  For our work with CFPB, we have used Git and Github for these purposes.  

Git is a software installed locally and is manipulated through command-line interface.  , by itself, tracks revisions to a developer's code and saves them in a documented series of edits called commits.  It is also crucial in enabling multiple developers to work together on a single project.  By using Git, those working on a project can compare changes in different commits, revert to a previous version as well as work on new features in a separate environment (branch).  This process is fast and ensures data integrity.

GitHub is a hub for git repositories.  a Web-based Git version control repository hosting service. It provides all of the distributed version control and source code management (SCM) functionalities of Git while topping it with a few of its own features. It also adds
fork: Or commonly known as forking is copying a repository from one user’s account when you don’t have the write access to it. So you can just copy it and modify it under your own account.
pull: When you have made the changes in codes that you have copied and want to share them with its original order. Then you can send a notification called a “pull request” to them. 
merge: Now the user who is the owner of those codes, if, finds your changes relevant can merge the changes found in your repo with the original repo, by just button click.


Version Control System (VCS). For a better picture, you can think it as a ‘database’.  Within this database, VCS takes snapshots of your entire project and stores them as versions. Now with the help of these snapshots, you can easily compare the versions and switch between them as per the need. Check out the below picture which shows the entire process:

Version control creates proper workflows which help in preventing the chaos among people using their own development process with different and incompatible tools. 
Each version has a description of what the changes in this version are done. These descriptions help in tracking the changes in the code by version.
VCS synchronizes the versions and ensures that your changes don’t conflict with others using the same repository. 
VCS helps in keeping the history of changes as other people save new versions of your code.  This history can be reviewed to find out by whom, why, and when changes were done.
The VCS automation features save yours as well as your teams time and generate consistent results by performing testing, code analysis, and deployment whenever any new versions are saved.

Git also is known as distributed version control system which means using Git you can push and pull yours as well as others changes to other people’s machines:


Now, using Git you can work on the same copy as your team member. But the copy on which you will be working, won’t reflect any of the changes in the main directory unless and until you pull your collaborator’s changes and push back your own changes.

As told, Git is a version control system which tracks the changes when working with computer codes while GitHub is It is a heaven for the developers where they can store their projects and get connected with like-minded people. You can think it as “cloud for codes”.

 It literally is a hub for the Git repositories which you can use, simply by creating a free account on the GitHub. 


1. It is a software	1. It is a service
2. It is installed locally on the system	2. It is hosted on  Web
3. It is a command line tool	3. It provides a graphical interface
4. It is a tool to manage different versions of edits, made to files in a git repository	4. It is a space to upload a copy of the Git repository
5. It provides functionalities like Version Control System Source Code Management	5. It provides functionalities of Git like VCS, Source Code Management as well as adding few of its own features

"Git is a free and open source distributed version control system designed to handle everything from small to very large projects with speed and efficiency

Git is a distributed peer-peer version control system. Each node in the network is a peer, storing entire repositories which can also act as a multi-node distributed back-ups. There is no specific concept of a central server although nodes can be head-less or 'bare', taking on a role similar to the central server in centralised version control systems.

What is GitHub:

"GitHub is a web-based Git repository hosting service, which offers all of the distributed revision control and source code management (SCM) functionality of Git as well as adding its own features."

Github provides access control and several collaboration features such as wikis, task management, and bug tracking and feature requests for every project.

You do not need GitHub to use Git.

GitHub (and any other local, remote or hosted system) can all be peers in the same distributed versioned repositories within a single project.

Github allows you to:

Share your repositories with others.
Access other user's repositories.
Store remote copies of your repositories (github servers) as backup of your local copies.

Git is a revision control system, a tool to manage your source code history.

GitHub is a hosting service for Git repositories.

So they are not the same thing: Git is the tool, GitHub is the service for projects that use Git.

If this project of yours is new, then you can still commit to your local Git, then you can push to GitHub later on. You will need to add your GitHub repo as a 'remote repository' in your Git setup.

GitHub flow is a lightweight, branch-based workflow that supports teams and projects where deployments are made regularly.  Simple steps that can be taken to reduce development risk and improve efficiency

GitHub's primary 'value-add' is that it provides a cloud based platform for Git. That in itself is awesome. On top of that, GitHub also offers:

simple task tracking
a GitHub desktop app
online file editing
branch protection rules
pull request features
organizational tools
interaction limits for hotheads
emoji support!!! :octocat: :+1:

## <img width="40" alt="Screen Shot 2020-05-11 at 4 54 11 PM" src="https://user-images.githubusercontent.com/34319929/81610847-269f8a00-93a8-11ea-85c2-2ec222c7ca79.png">Create a Branch

Branching is a core concept in Git, and the entire GitHub flow is based upon it. There's only one rule: anything in the master branch is always deployable.

When you create a branch in your project, you're creating an environment where you can try out new ideas. Changes you make on a branch don't affect the master branch, so you're free to experiment and commit changes, safe in the knowledge that your branch won't be merged until it's ready to be reviewed by someone you're collaborating with.

## <img width="40" alt="Screen Shot 2020-05-11 at 4 52 36 PM" src="https://user-images.githubusercontent.com/34319929/81610844-2606f380-93a8-11ea-8fc4-99fd6ba848c5.png">Add Commits

Review every change before committing. Use the diff function!
Commit often – every commit provides a rollback position.
Developers must commit their own changes only.

Make extensive, detailed notes in the check-in comments about why the changes were made.

## Open a Pull Request
Use the pull request template provided here, including any supplemental information needed to understand it.

This pull request changes...
expected change 1
expected change 2
This pull request is ready to merge when...
 Tests have been updated (and all tests are passing)
 This code has been reviewed by someone other than the original author
 The experience passes a basic manual accessibility audit (keyboard nav, screenreader, text scaling) OR an exemption is documented
 The change has been documented
 Associated OpenAPI documentation has been updated
 Changelog is updated as appropriate
This feature is done when...
 Design has approved the experience
 Product has approved the experience

## <img width="40" alt="Screen Shot 2020-05-11 at 4 54 18 PM" src="https://user-images.githubusercontent.com/34319929/81610846-2606f380-93a8-11ea-9723-5cd375a0034a.png">Discuss and Review Your 
## Code

## Deploy

## <img width="40" alt="Screen Shot 2020-05-11 at 4 52 01 PM" src="https://user-images.githubusercontent.com/34319929/81610843-2606f380-93a8-11ea-80d1-611afe01abde.png">Merge

  - Merge Process



Starting with the basics, choose a source control system.
Keep your source code in source control (but not the files generated / compiled from it).

Ensure the working file is from the latest version of the source file.

Only check-out the file being worked upon.

Check in immediately after alterations are completed.





 This guide explains how and why GitHub flow works.





Use the ignore button for files that should not be committed, consider adding pre-commit filters to prevent the wrong kinds of file (such as accidental check-ins of personal user settings docs) from entering source control.

Ensure external dependencies are added to the source control! Quite often, everything works great on the contributing developers' system but not elsewhere simply because they forgot to add dependent files to the system.





Because of this, it's extremely important that your new branch is created off of master when working on a feature or a fix. 