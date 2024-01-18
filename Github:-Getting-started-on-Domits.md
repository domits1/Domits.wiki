# Github: Getting started on Domits

### Clone a Repository:
`git clone <repository_url>`


### make sure you are on the develop with the commandline in your ide:
`git status`

```
git status
On branch develop
Your branch is up to date with 'origin/develop'.

nothing to commit, working tree clean
```

if you are not on the correct branch do:

``git checkout develop``


# Branching 
make a branch based on the feature you are working on. lets do as a example a contactpage

### Create a New Branch:
`git checkout -b <branch_name>` <br><br>
the -b makes a new branch. make sure you always make a new branch from the develop branch for the latest Domits version.
if you are unsure do checkout develop. 

# Working on a feature
### page based feature example

if you for example were to work on a feature like a contact page.

navigate to the component folder in the source directory. and make a new folder (contact)
inside of this folder make Contact.js (uppercase) and contact.css (lowercase)

the page structure will be implemented inside of the js and the style will be adjusted with the css file.

it should look as following:

- src/
  - components/
    - contact/
      - Contact.js
      - contact.css

# while working on a feature
make sure to backup your progress. you should do it like this:

### add

git add is like putting items into the lunchbox: Before you leave for school, you decide what items you want to take with you (changes you made to your project). You pick up your sandwich, apple, and juice box and put them in your lunchbox (stage these changes).

you can add/stage it with the command:  `git add .`

### commit

git commit is like closing the lunchbox and labeling it: Once you've put everything in your lunchbox, you close it and stick a label on it (commit your changes). The label helps you remember what's inside, like "Lunch for school tomorrow" (your commit message helps you remember what changes you made).

you can commit it with the command:  `git commit -m 'here you write the message'`

### push
and last but not least pushing your progress. this allows you to send your code to github (the cloud). pushing your work is the same as sharing your work. if you dont push your progress it does not exist for the rest of the team.

you can push with the following command:  `git push origin`
this will push your code to the code-cloud, good work!

A side note. it can happend that you get this message in your terminal: no upstream use: git push --set-upstream <remote> <branch>. **if you see this just copy the command and paste in the terminal. the rest will go automaticly**

