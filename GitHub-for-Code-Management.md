Our small multi-developer teams have a critical need to manage the code bases that they work on for each project.  We use a distributed version control system (DVCS) for this purpose, which brings about the proper workflows and creates a cohesive development process.  For our work with CFPB, we have used **_Git_** and **_Github_**.  

**_Git_** is a free, open-source software, installed locally and manipulated through command-line interface, that tracks revisions to a developer's code.  Individual revisions are saved as a _commit_ and the commit history is available for developers to compare to previous versions or rollback changes.  This version control is crucial in enabling multiple developers to work together on a single project.  By using Git, those working on a project can feel comfortable that new work will not be merged into the master copy of the work until it has been properly vetted.  This process is fast and ensures data integrity.

**_GitHub_** is a cloud-based Git version control repository hosting service for Git. It provides all of the distributed version control and source code management (SCM) functionalities of Git and adds some additional features that makes collaborating on a project easier.  The GitHub additional functionality that is essential to our distributed teams are the following: 
- #### Fork: We have made a **_fork_** (a copy) of the CFPB central cfgov-refresh repository onto the Raft server so that we can develop the Money Tools and test them internally without any compromise to the CFPB master copy of the software.  
- #### Pull: We take advantage of this feature internally when we want to merge new code into our primary branch as well as when we want to merge our finished code into the CFPB central cfgov-refresh master.
- #### merge: Once any changes are properly evaluated, they are merged into the primary branch on the Raft fork.  Then, upon final approval of our code, our primary branch will be merged into the CFPB central cfgov-refresh master.  This merging happens with just a click of a button.









simple task tracking
a GitHub desktop app
online file editing
branch protection rules
pull request features
organizational tools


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



Version Control System (VCS). For a better picture, you can think it as a ‘database’.  Within this database, VCS takes snapshots of your entire project and stores them as versions. Now with the help of these snapshots, you can easily compare the versions and switch between them as per the need. Check out the below picture which shows the entire process:

Version control creates proper workflows which help in preventing the chaos among people using their own development process with different and incompatible tools. 
Each version has a description of what the changes in this version are done. These descriptions help in tracking the changes in the code by version.
VCS synchronizes the versions and ensures that your changes don’t conflict with others using the same repository. 
VCS helps in keeping the history of changes as other people save new versions of your code.  This history can be reviewed to find out by whom, why, and when changes were done.
The VCS automation features save yours as well as your teams time and generate consistent results by performing testing, code analysis, and deployment whenever any new versions are saved.

Git also is known as distributed version control system which means using Git you can push and pull yours as well as others changes to other people’s machines:


Now, using Git you can work on the same copy as your team member. But the copy on which you will be working, won’t reflect any of the changes in the main directory unless and until you pull your collaborator’s changes and push back your own changes.

As told, Git is a version control system which tracks the changes when working with computer codes while GitHub is It is a heaven for the developers where they can store their projects and get connected with like-minded people. You can think it as “cloud for codes”.

 






Git is a distributed peer-peer version control system. Each node in the network is a peer, storing entire repositories which can also act as a multi-node distributed back-ups. There is no specific concept of a central server although nodes can be head-less or 'bare', taking on a role similar to the central server in centralised version control systems.