Web payments

# Introduction

Payments on Domits are handled with and through Stripe.

There are a multiple components to work with, as listed below:

- Stripe Connect
- Front-end integration
- Back-end integration
- Host & Guest components

# Stripe Connect

Hosts that want to list their accommodations on Domits will need to create a Stripe Connect account that is connected to our Domits Business Stripe account. 

This is done by initializing Stripe with a Node package using an API key that is found under the developers tab in the Stripe Business account.
This API key however, is a secret key and should not be exposed to the front-end. So what we have done is make a button that calls an API endpoint which runs a lambda function in our AWS Backend.

This button is found in components/hostdashboard/Pages.js. It uses the API called HostOnboardingAPI which is a trigger for the lambda function called CreateStripeAccount. The button also makes use of current user information which is gathered using Cognito.
The code for that looks like this:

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

The lambda function uses this information and the stripe package to create a connected stripe account and generate an URL for the Host to onboard into Stripe.

[Payment flow Domits com](https://github.com/domits1/Domits/assets/108460857/c36e91bb-46d7-4ddf-81a4-215d3c6d3ce7)