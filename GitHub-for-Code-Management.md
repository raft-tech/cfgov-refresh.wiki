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