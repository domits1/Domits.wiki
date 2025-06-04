[Web payments](https://github.com/domits1/Domits/issues/163)



Sequence diagram:
![afbeelding](https://github.com/user-attachments/assets/88f314cf-76a5-4a2b-9aeb-b046f029cd96)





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


![afbeelding](https://github.com/user-attachments/assets/e5883665-d67e-4f07-bdfa-8357502de5bc)

# Payment Formula:
The current formula for calculating total costs is:
`roomrate * 1.15 + cleaning * nights`
This is not the defined version, and can be changed at any moment.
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

# Front-end integration

The front-end components that interact with Stripe with their explanations.

## Pages.js

domits/web/src/components/hostdashboard/Pages.js

This component is the navigation bar that is used on the host dasbhoard. The last button on this navbar is the "Set up payments"/"Go to Stripe dasbhoard" button. There are 2 parts to this component that are related to our Stripe Connect onboarding process.

1. 
```
  useEffect(() => {
    const setUserEmailAsync = async () => {
      try {
        const userInfo = await Auth.currentUserInfo();
        setUserEmail(userInfo.attributes.email);
        setCognitoUserId(userInfo.attributes.sub);
        const response = await fetch(`https://2n7strqc40.execute-api.eu-north-1.amazonaws.com/dev/CheckIfStripeExists`, {
          method: 'POST',
          headers: {
            'Content-type': 'application/json; charset=UTF-8',
          },
          body: JSON.stringify({ sub: userInfo.attributes.sub }),
        });
        const data = await response.json();
        if (data.hasStripeAccount) {
          setStripeLoginUrl(data.loginLinkUrl);
        }
      } catch (error) {
        console.error("Error fetching user data or Stripe status:", error);
      } finally {
        setLoading(false);
      }
    };
    setUserEmailAsync();
  }, []);

```
This code simply uses the Auth package from AWS to retrieve the current user's email and CognitoUserId and then sends the CognitoUserId to a Lambda function that checks our stripe_connected_accounts to determine whether the current user has a Stripe account or not. This is important because based on this the button on the front-end will change between creating a stripe account and sending the user to their stripe dashboard.

2.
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

This function serves the purpose of sending the user to the Stripe connect onboarding process by sending the user's email to another Lambda function. This Lambda uses the Stripe npm package to create an onboarding link linked to the email of the user.

 
## BookingOverview.js

domits/web/src/components/booking/BookingOverview.js

```
const stripePromise = loadStripe('pk_live_51OAG6OGiInrsWMEcQy4ohaAZyT7tEMSEs23llcw2kr2XHdAWVcB6Tm8F71wsG8rB0AHgh4SJDkyBymhi82WABR6j00zJtMkpZ1');
```

You will find this initiation of Stripe at the top of the component.


```
const initiateStripeCheckout = async () => {
        if (!cognitoUserId || !ownerStripeId) {
            console.error('Cognito user ID or Owner Stripe ID is not available.');
            setError('Cognito user ID or Owner Stripe ID is not available.');
            return;
        }

        const paymentID = generateUUID();
        const userId = cognitoUserId;
        const accommodationTitle = accommodation.Title;
        const accommodationId = id;
        const ownerId = accommodation.OwnerId;
        const basePrice = Math.round(accommodation.Rent * numberOfDays * 100); // Convert to cents and round to ensure integer
        const totalAmount = Math.round(basePrice * 1.15 + cleaningFee); // Total amount including 15% fee, rounding to ensure integer
        const startDate = checkIn;
        const endDate = checkOut;

        const successQueryParams = new URLSearchParams({
            paymentID,
            accommodationTitle,
            userId,
            accommodationId,
            ownerId,
            State: "Accepted",
            price: totalAmount / 100, // Convert back to EUR for display
            startDate,
            endDate
        }).toString();
        const cancelQueryParams = new URLSearchParams({
            paymentID,
            accommodationTitle,
            userId,
            accommodationId,
            ownerId,
            State: "Failed",
            price: totalAmount / 100, // Convert back to EUR for display
            startDate,
            endDate
        }).toString();

        const successUrl = `${currentDomain}/bookingconfirmation?${successQueryParams}`;
        const cancelUrl = `${currentDomain}/bookingconfirmation?${cancelQueryParams}`;

        const checkoutData = {
            userId: cognitoUserId,
            basePrice: basePrice, // Already in cents
            totalAmount: totalAmount, // Already in cents
            currency: 'eur',
            productName: accommodation.Title,
            successUrl: successUrl,
            cancelUrl: cancelUrl,
            connectedAccountId: ownerStripeId,
        };

        try {
            const response = await fetch('https://3zkmgnm6g6.execute-api.eu-north-1.amazonaws.com/dev/create-checkout-session', {
                method: 'POST',
                body: JSON.stringify(checkoutData),
                headers: {
                    'Content-Type': 'application/json; charset=UTF-8',
                },
            });

            if (!response.ok) {
                throw new Error(`HTTP error! Status: ${response.status}`);
            }

            const result = await response.json();
            const stripe = await stripePromise;
            const { error } = await stripe.redirectToCheckout({ sessionId: result.sessionId });

            if (error) {
                console.error('Stripe Checkout error:', error.message);
                setError('Stripe Checkout error: ' + error.message);
            }
        } catch (error) {
            console.error('Error initiating Stripe Checkout:', error);
            setError('Error initiating Stripe Checkout. Please try again later.');
        } finally {
            setIsProcessing(false);
        }
    };
```

Big function. We're only interested in CheckoutData and the API call. CheckoutData is dynamically taken from the component that comes before this page, which is ListingDetails.js. That data is sent to the Lambda function called CreateStripeCheckout, which makes a checkout session and sends back the link to the checkout. We then take this link and send the user to it for them to pay for the accommodation.


# Back-end integration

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

When we take a closer look at these Lambda's and API's, we can see that there is usage of JSON formatted information. In order for the API to carry this information however, we need to configure parameter mapping. This is done in the "Routes" screen of any API. (See screenshot:)

![image](https://github.com/domits1/Domits/assets/133259438/8b6a6a92-00dc-42c5-9f74-189cba721135)


## Checking logs

Checking logs is rather simple, it is done through AWS CloudWatch. You just have to go to "Log groups" and find the specific log group for you Lambda Function. Keep note however that CloudWatch sometimes puts logs that are hours apart in the same log. Also sometimes logs will take some time before appearing in the group.


## Overall configuration

If you make a lambda function, always remember to evaluate whether this function needs more than 3 seconds to execute. Because if it does, you will have to change the timeout timer as this sits at 3 seconds by default.

Don't forget to add the Layers that you need for your code to work.

Don't forget to set the environment variables if you have to use them. (In the case of Payment functions this will most likely be needed to initiate Stripe).


# Host & Guest difference(s)
 
The difference between the Host and Guest experiences regarding Payments is that the Host has to a little more work in order to be able to receive payments. Guests simply checkout through a Stripe hosted page. Hosts have to create a Stripe account that is connected to our Stripe business account in order to receive payments. This way we can collect our fee and pay out the hosts.