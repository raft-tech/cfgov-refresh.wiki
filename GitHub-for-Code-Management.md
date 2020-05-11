 - [Pull Requests](https://github.com/raft-tech/cfgov-refresh/wiki/Pull-Request-Template)
  - Merge Process


Simple steps that can be taken to reduce development risk and improve efficiency
Starting with the basics, choose a source control system.
Keep your source code in source control (but not the files generated / compiled from it).

Ensure the working file is from the latest version of the source file.

Only check-out the file being worked upon.

Check in immediately after alterations are completed.

Review every change before committing. Use the diff function!

Commit often – every commit provides a rollback position.

Make extensive, detailed notes in the check-in comments about why the changes were made.

Developers must commit their own changes only.

Use the ignore button for files that should not be committed, consider adding pre-commit filters to prevent the wrong kinds of file (such as accidental check-ins of personal user settings docs) from entering source control.

Ensure external dependencies are added to the source control! Quite often, everything works great on the contributing developers' system but not elsewhere simply because they forgot to add dependent files to the system.