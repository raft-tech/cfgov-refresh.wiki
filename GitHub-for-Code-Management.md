Our small multi-developer teams have a critical need to manage the code bases that they work on for each project.  We use a distributed version control system (DVCS) for this purpose, which brings about the proper workflows and creates a cohesive development process.  For our work with CFPB, we have used **_Git_** and **_Github_**.  

**_Git_** is a free, open-source software, installed locally and manipulated through command-line interface, that tracks revisions to a developer's code.  Individual revisions are saved as a _commit_ and the commit history is available for developers to compare to previous versions or rollback changes.  This version control is crucial in enabling multiple developers to work together on a single project.  By using Git, those working on a project can feel comfortable that new work will not be merged into the master copy of the work until it has been properly vetted.  This process is fast and ensures data integrity.

**_GitHub_** is a cloud-based Git version control repository hosting service for Git. It provides all of the distributed version control and source code management (SCM) functionalities of Git and adds some additional features that makes collaborating on a project easier.  The GitHub additional functionality that is essential to our distributed teams are the following: 
- **Fork**: We have made a **_fork_** (a copy) of the CFPB central cfgov-refresh repository onto the Raft server so that we can develop the Money Tools and test them internally without any compromise to the CFPB master copy of the software.  
- **Pull**: We take advantage of this feature internally when we want to merge new code into our primary branch as well as when we want to merge our finished code into the CFPB central cfgov-refresh master.
- **Merge**: Once any changes are properly evaluated, they are merged into the primary branch on the Raft fork.  Then, upon final approval of our code, our primary branch will be merged into the CFPB central cfgov-refresh master.  This merging happens with just a click of a button.




## Our GitHub flow


### <img width="25" alt="Screen Shot 2020-05-11 at 4 54 11 PM" src="https://user-images.githubusercontent.com/34319929/81610847-269f8a00-93a8-11ea-85c2-2ec222c7ca79.png">Create a Branch
Branching is a core concept in Git and where our workflow begins.  We create a new branch off the primary development branch,_My-Money-Calendar_ in order to develop new features or evaluate any new ideas.  Changes made on these branches will not affect the primary development branch so the developer may experiment and commit changes without concern.  Your branch will not be merged until further down the development workflow.

### <img width="25" alt="Screen Shot 2020-05-11 at 4 52 36 PM" src="https://user-images.githubusercontent.com/34319929/81610844-2606f380-93a8-11ea-8fc4-99fd6ba848c5.png">Add Commits
Developers at Raft are encouraged to _commit_ often and only commit changes that they have, themselves, completed.  Each commit creates a rollback position in the codebase.  Also, team members are asked to include explanatory messages on each commit. The list of messages from these commits can be critical to reconstructing the thought process of the developer.

### <img width="25" alt="Screen Shot 2020-05-11 at 4 53 44 PM" src="https://user-images.githubusercontent.com/34319929/81622676-a2590100-93bf-11ea-8c2e-446b9c2fbe70.png">Open a Pull Request
A Pull Request (PR) initiates a conversation about the associated commits.  We use a standardized template that developers complete when submitting a PR.  Any other supporting information and screenshots are included also.  In general, we expect every PR to follow this pattern:

 - _This pull request changes_...
     - The first expected change is...
     - The second expected change is..
 - _This pull request is ready to merge when_...
      - Tests have been updated (and all tests are passing).
      - This code has been reviewed by someone other than the original author.
      - The experience passes a basic manual accessibility audit (keyboard nav, screenreader, text scaling) OR an exemption is documented.
      - The change has been documented.
      - Associated OpenAPI documentation has been updated.
      - Changelog is updated as appropriate.
- _This feature is done when_...
      - Design has approved the experience.
      - Product has approved the experience.

Ensure external dependencies are added to the source control! Quite often, everything works great on the contributing developers' system but not elsewhere simply because they forgot to add dependent files to the system.

### <img width="25" alt="Screen Shot 2020-05-11 at 4 54 18 PM" src="https://user-images.githubusercontent.com/34319929/81610846-2606f380-93a8-11ea-9723-5cd375a0034a.png">Discuss and Review Your Code

The discussion thread on the Pull Request is a conversation between the developer and the reviewer(s).  There may be questions about the functionality of the code.  It is also an opportunity to make sure that the new code adheres to **CFPB** style, content and accessibility guidelines.  Often the conversation will consists of back and forth until the reviewer is satisfied that all criteria is met and approves the PR.  The new code is, then, ready to be merged into the main feature branch.

### Deploy

### <img width="25" alt="Screen Shot 2020-05-11 at 4 52 01 PM" src="https://user-images.githubusercontent.com/34319929/81610843-2606f380-93a8-11ea-80d1-611afe01abde.png">Merge

Once the code passes the review process, it is merged.  The merge process preserves a record of the historical changes to your code and is searchable.  The value of this is that a future member of the team can go back and understand the changes and the rationale involved.



