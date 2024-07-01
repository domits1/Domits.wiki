Web payments

# Introduction

Payments on Domits are handled with and through Stripe.

Stripe's own documentation: https://docs.stripe.com/

Their documentation is vast and covers pretty much everything.

There are a multiple components to work with, as listed below:

- The Payment logic
- Stripe Connect
- Front-end integration
- Back-end integration
- Host & Guest differences

## Used packages:

- @stripe/react-stripe-js
- @stripe/stripe-js


# Payment logic:

![Payment flow Domits com](https://github.com/domits1/Domits/assets/108460857/c36e91bb-46d7-4ddf-81a4-215d3c6d3ce7)

# Stripe Connect

Hosts that want to list their accommodations on Domits will need to create a Stripe Connect account that is connected to our Domits Business Stripe account. 

This is done by initializing Stripe with a Node package using an API key that is found under the developers tab in the Stripe Business account.
This API key however, is a secret key and should not be exposed to the front-end. So what we have done is make a button that calls an API endpoint which runs a lambda function in our AWS Backend.

This button is found in components/hostdashboard/Pages.js. It uses the API called HostOnboardingAPI which is a trigger for the lambda function called CreateStripeAccount. The button also makes use of current user information which is gathered using Cognito.
The code for collecting current user info looks like this:

```
useEffect(() => {
    const setUserEmailAsync = async () => {
      try {
        const userInfo = await Auth.currentUserInfo();
        setUserEmail(userInfo.attributes.email);
        setCognitoUserId(userInfo.attributes.sub);
```

The first part of this useEffect uses the Auth package from AWS to check current user info and save it into states. 

Then, in this following piece of code that information is sent to the backend:

```
async function handleStripeAction() {
    if (stripeLoginUrl) {
      window.open(stripeLoginUrl, '_blank');
    } else if (userEmail && cognitoUserId) {
      const options = {
        userEmail: userEmail,
        cognitoUserId: cognitoUserId
      };
      try {
        const result = await fetch('https://zuak8serw5.execute-api.eu-north-1.amazonaws.com/dev/CreateStripeAccount', {
          method: 'POST',
          body: JSON.stringify(options),
          headers: {
            'Content-type': 'application/json; charset=UTF-8',
          },
        });
        if (!result.ok) {
          throw new Error(`HTTP error! Status: ${result.status}`);
        }
        const data = await result.json();
        window.location.replace(data.url);
      } catch (error) {
        console.log(error);
      }
    } else {
      console.error('User email or cognitoUserId is not defined.');
    }
  }
```
As you can see in the code, it is being made sure that the information we need to send to the backend is there, and the errors are caught.

The lambda function uses this information and the stripe package to create a connected stripe account and generate an URL for the Host to onboard into Stripe.

# Lambda functions regarding Payments

A couple of things you should know about the lambda functions:
- How they have acces to node packages.
- Their API triggers.
- How to check their logs.
- Overall configuration.

## Lambda access to node packages:
Within AWS Lambda there are **layers**. Essentially they are npm packages installed locally, which are then compressed into .zip files to upload them to AWS for use within Lambda.

Here is how a Lambda package layer is made;

#### Step 1: Create a Directory for Your Layer
- First, create a directory where you will prepare the contents for your Lambda layer.

in terminal/bash/cmd:
```
mkdir my-layer

cd my-layer
```
#### Step 2: Create a nodejs Directory
- AWS Lambda layers for Node.js require a specific structure. Create a nodejs directory inside your layer directory.

in terminal/bash/cmd:
```
mkdir nodejs

cd nodejs
```
#### Step 3: Install the Required Packages
Install the Stripe package (or any other required packages) inside the nodejs directory.

in terminal/bash/cmd:
```
npm init -y

npm install stripe
```
#### Step 4: Zip the Contents
Navigate back to the root of your layer directory and zip the contents.

in terminal/bash/cmd:
```
cd ..

zip -r my-layer.zip nodejs
```
#### Step 5: Upload the Layer to AWS Lambda
Now, you need to upload the zipped file to AWS Lambda to create your layer. You can do this via the AWS Management Console.

#### Using AWS Management Console:

- Go to the [AWS Lambda Console](https://console.aws.amazon.com/lambda/).
- In the left panel, click on "Layers".
- Click on the "Create layer" button.
- Provide a name, description, and upload the my-layer.zip file.
- Choose the appropriate runtime (e.g., Node.js 14.x).
- Click "Create".

Now, on the page of any Lambda function's code tab, you can scroll down and find the layers section and add it there.

## Lambda API Gateway trigger

The Lambda functions that we use to realise payments on Domits are triggered through the front-end using API endpoints that are made with API Gateway. You have the option to manually make an API Gateway and connect it to a Lambda function of choice, or you can make one automatically using the "Triggers" section in the Lambda function itself. The automatic way is easier and the latest Lambda functions related to Stripe have been made automatically instead of manually as so improve efficiency.

When we take a closer look at these Lambda's and API's, we can see that there is usage of JSON formatted information. In order for the API to carry this information however, we need to configure parameter mapping. This is done in the "Routes" screen of any API.


## Checking logs

Checking logs is rather simple, it is done through AWS CloudWatch. You just have to go to "Log groups" and find the specific log group for you Lambda Function. Keep note however that CloudWatch sometimes puts logs that are hours apart in the same log. Also sometimes logs will take some time before appearing in the group.

