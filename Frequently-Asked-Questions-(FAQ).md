### What is Git?
Git is a distributed version control system used for tracking changes in source code during software development. It allows multiple developers to collaborate on a project efficiently.

### What is GitHub?
GitHub is a web-based platform that provides hosting for software development and version control using Git. It offers additional features like issue tracking, pull requests, and collaboration tools.


### How do I clone a repository from GitHub?
To clone a repository from GitHub, use the following command:
<br><br>
`git clone <repository_url>`
<br><br>
Replace <repository_url> with the actual URL of the repository.

### How can I check the status of my local repository?
To check the status of your local repository and see which files are staged or modified, use:
<br><br>
`git status`

### What is the difference between 'git add' and 'git commit'?
git add is like putting items into the lunchbox:
Before you leave for school, you decide what items you want to take with you (changes you made to your project).
You pick up your sandwich, apple, and juice box and put them in your lunchbox (stage these changes).
<br>

git commit is like closing the lunchbox and labeling it:
Once you've put everything in your lunchbox, you close it and stick a label on it (commit your changes).
The label helps you remember what's inside, like "Lunch for school tomorrow" (your commit message helps you remember what changes you made).
<br>

#### So, in Git terms:
* git add is preparing the changes you want to save (like putting items in your lunchbox).
* git commit is actually saving those changes with a note about what you did (like closing the lunchbox and labeling it).
<br>

Remember, just like you wouldn't leave your lunchbox open and unpacked, it's a good idea to git add and git commit to keep your project organized!

### How do I create a new branch?
To create a new branch, use the following command:
`git branch <branch_name>`

### How do I switch to a different branch?
To switch to a different branch, use:
`git checkout <branch_name>`

### Why is pulling branches regularly important?
Regularly pulling branches ensures that your local repository is up-to-date with the latest changes from the remote repository. It helps prevent merge conflicts and keeps the team synchronized.

### What should I do if I encounter a merge conflict?
If you encounter a merge conflict, you'll need to resolve it manually. Use the following steps:

1. Identify the conflicting files.
2. Edit the files to resolve conflicts.
3. Add the resolved files using git add.
4. Complete the merge with git merge.

### What makes merging important?
Merging is crucial for integrating changes made in different branches. It allows multiple developers to collaborate on the same codebase while maintaining a coherent and up-to-date project. Regular merging ensures that new features, bug fixes, and improvements are smoothly incorporated into the main branch.
