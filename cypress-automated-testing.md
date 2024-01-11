first make a test for what you want for example:

a authentication script that checks if all forms of auth work. loging in registering etc

| ![Image 1](https://github.com/domits1/Domits/assets/54837793/494f8963-c6e9-4f92-8dd5-13edebbd4c6f) | ![Image 2](https://github.com/domits1/Domits/assets/54837793/98cf8c9b-47f3-4d07-b679-59e3af1fef86) |
|---|---|


the automated tests are setup as a feature in github. to make sure it works we have to use the following folder structure:

- root/
  - .github/
    - workflow/

git actions will be triggerd based on the files within the workflow. create now i new file named: ci.yml

![image](https://github.com/domits1/Domits/assets/54837793/5992c374-94c6-4c21-bd14-84a13411595d)

within this script you can add actions github can take. for now the following script is used:

```

name: Cypress Tests

on:
  push:
    branches:
      - 'cypress'

jobs:
  cypress-run:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      # Install NPM dependencies, cache them correctly
      - name: Install dependencies
        run: |
          npm ci --verbose

      - name: Cypress install
        uses: cypress-io/github-action@v6
        with:
          runTests: false

      # and run all Cypress tests
      - name: Cypress run
        uses: cypress-io/github-action@v6
        with:
          build: npm run build
          start: npx vite --host

```

this script will run every test available in the cypress branch. make sure to adjust the branch name to the branch you want to test. (most likely develop)

the only thing left to do is push it to github. after pushing go to actions 

![image](https://github.com/domits1/Domits/assets/54837793/77b51d99-6689-4702-ad10-a4baf7d347ed)


this particular build failed. by clicking on the test you can see why the test failed

![image](https://github.com/domits1/Domits/assets/54837793/78ba2028-e460-4182-8fb2-728fc90d0b7d)

that the overall test failed does not mean that every test failed. this one in particular passed 124 tests.

if you click on the cypress-run button above you can view the log.

![image](https://github.com/domits1/Domits/assets/54837793/1b2feaf3-4816-4a93-8a65-2868f23dfbab)

in this example he tries to click on a button that does not exist. make sure to adjust the tests to the correct features within a branch

if you for example try to click a button within a test script that does not exist on a certain branch you will get errors like this. from here on forward its trial and error.



