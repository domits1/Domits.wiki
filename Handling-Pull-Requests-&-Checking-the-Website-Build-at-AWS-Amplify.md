# Handling Pull Requests and Checking the Website Build at AWS Amplify

## Creating a Pull Request

Ensure Your **OWN** Branch `<your-feature-branch>` is Up-to-Date:

```git checkout <your-feature-branch>```

`git pull origin acceptance` # Fetch the latest changes from acceptance

```$git merge origin acceptance```  # Merge acceptance into your branch

Push Your Changes:

`git push origin <your-feature-branch>`

## Open a Pull Request:

- Navigate to your repository on GitHub and click on the "New pull request" button.
- Select your feature branch as the source and the acceptance branch as the target.
- Fill in the pull request template.
- Assign Reviewers and Labels.
- Assign appropriate reviewers and labels to your pull request to ensure it gets reviewed promptly.

# Reviewing a Pull Request

## Review Code Changes:

Examine the code changes in the "Files changed" tab.
Ensure the code adheres to the project's coding standards and guidelines.
Test the Changes:

`git checkout <branch-name>`

## Provide Feedback:

Leave comments on specific lines of code if you find issues or have suggestions.
Approve the PR if it meets the criteria or request changes if necessary.

## Approve the Pull Request:

Once all feedback is addressed, approve the pull request.

## Final Review:

Ensure all checks have passed and there are no outstanding comments or requested changes.

## Merge the PR:

Use the "Squash and merge" option to combine all commits into a single commit.

## Delete the Branch (optional):
If the option on the pull request for deleting the branch is selected, then delete the branch.

# Checking the Website Build at AWS Amplify
## AWS Amplify Overview

AWS Amplify is a set of tools and services for building scalable full-stack applications.
It offers continuous deployment and hosting for web applications.

## Accessing AWS Amplify Console

- Navigate to the AWS Management Console and log in with your credentials.

- In the AWS Management Console, search for "Amplify" and select "AWS Amplify" from the search results.

- In the AWS Amplify Console, select the application you are working on.

## Monitoring Build Status

In the AWS Amplify Console, go to the "Builds" section to see the status of the latest build.

If a build fails, review the build logs to identify the cause of the failure.

## Resolving Build Issues

Use the build logs to pinpoint the exact cause of the failure.

Once you have identified the problem, fix it in your local development environment.

Push the Fix:

    `git add .`
    `git commit -m "Fix build issue"`
    `git push origin <your-feature-branch>`

## Monitor the New Build:

Go back to the AWS Amplify Console to ensure the new build succeeds.

If issues persist, repeat the troubleshooting steps.

## Important things to know:

### For reviewers:
Make sure that if changes are made by the developer who created the pull request, the pull request is reviewed again. Also, make sure to check at least a few times a day to see if any changes have been made by the developer.

### For developers creating pull requests:
Make sure to read the review carefully, and if changes are requested, make sure to apply them to your pull request. I've noticed that when reviews are made and changes are requested, nothing ends up being adjusted.

Pull requests that are not responded to within 1 week will be closed. I will give developers this week to make the necessary changes to their pull requests and for new reviews to be done once those changes are made.

By following these guidelines, you can efficiently handle pull requests and ensure the stability and reliability of your web application builds using AWS Amplify.