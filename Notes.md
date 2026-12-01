# Git Lesson

## The lesson is offered by Telusko

- To use git, you need to issue 'git init'
- Initializing a directory with branch name "main" --> git init -b main
- To stage files --> git add FirstCode.txt, Notes.md
- To know all commits --> git log

### How many times can I commit = "Commit early, commit often."

- git is gonna issue a ticket(40 characters long) for each commit
- To skip a staging area to commit --> git commit -a -m "My third commit-skipping stage area"
- To know what exactly has changed(Working Directory) --> git diff
- To know what exactly has changed(When staged) --> git diff --staged

When working on a project there will be instances where you will be having files containing username and password. Those
files can't be pushed on GitHub. So you will need to exclude them. In this case, Creds.txt is that file. We can't push this 
file to GitHub, but we'll exclude it. After issueing the command "git rm --cached Creds.txt", that's when you can delete it.git
- To remove a file              --> git rm --cached Creds.txt

## REMOTE REPOSITORY
### HTTPS & SSH
HTTPS -> You have to verify yourself each time
SSH -> You setup once. Best for Daily use, many pushes

On CMD, --> ssh-keygen -o

* CONTINUE: 01:09:25
