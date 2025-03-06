![CI_CD](https://github.com/mostpros1/repository/assets/70891159/d03c3891-eb8d-4ed6-9e29-d4c1ead5d627)

## Git 
For version control we use git. Here's the 'official' tutorial: https://git-scm.com/docs/gittutorial


## pulling/update before you start
this is really important! 

### make sure you are on the acceptance branch
`git status`

```
git status
On branch acceptance
Your branch is up to date with 'origin/acceptance'.

nothing to commit, working tree clean
```

if you are not on the correct branch do:

``git checkout acceptance``

once you are on the correct branch use:

``git pull``


### pull request
if you are done with a certain feature or task navigate to: https://github.com/domits1/Domits/pulls

on this page you will create a pull request. a pull request is a not only a confirmation that you are done with your feature but also a request to implement your work on the project.

if you are on the page click on: new pull request

![image](https://github.com/domits1/Domits/assets/54837793/0ecce412-9b94-45bb-b13c-4a02224d42cf)

make sure that the left branch (base) is the acceptance branch. this is where your work goes to. the right branch should be the branch that you worked on.

(in this image above is no comparable code. in the case of your branch there will be log with the commits that you made)

if you made the right selections then click on: create pull request

![image](https://github.com/domits1/Domits/assets/54837793/fa1469e9-4e84-41d5-9f10-859b39f0901b)

in the title is the name of the feature (for example contact page)

and in the description should be what the feature is made of.

![image](https://github.com/domits1/Domits/assets/54837793/67e80e1a-a15b-4b0f-8535-ecd5c056fa03)

after you filled it in you can create the pull request. the git master will handle the rest









