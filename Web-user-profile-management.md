# User Management with AWS Cognito and AWS Amplify for Web

## Introduction

This guide outlines how to implement user management for web applications using AWS Cognito in conjunction with AWS Amplify. AWS Cognito offers a robust solution for authentication and user management, while AWS Amplify simplifies the integration of AWS services into web applications.

## Setting Up an AWS Cognito User Pool

### 1. Create a User Pool

- Log in to the AWS Management Console and navigate to the Amazon Cognito service.
- Click on "Manage User Pools" and then "Create a user pool".
- Provide a name for your user pool and configure the desired settings such as password requirements, multi-factor authentication, and account recovery.
- Click on "Create pool" to create the user pool.

### 2. Configure App Integration

- After creating the user pool, configure the app integration settings.
- Go to the "App clients" section and click on "Add an app client".
- Configure the app client settings including the app client name, refresh token settings, and OAuth 2.0 settings.
- Click on "Create app client" to create the app client.

### 3. Note Pool Details

- Make note of the User Pool ID and the App Client ID as they will be used in your web application's code.

## Integrating with AWS Amplify

### 1. Install AWS Amplify

- If you haven't already, install AWS Amplify in your web project by running the following command:
  ```
  npm install aws-amplify @aws-amplify/ui-react
  ```

### 2. Configure AWS Amplify

- Initialize AWS Amplify in your project by adding the following code to your JavaScript file:
  ```javascript
  import Amplify from 'aws-amplify';
  import awsconfig from './aws-exports';
  Amplify.configure(awsconfig);
  ```

### 3. Implement Authentication Components

- Utilize AWS Amplify's authentication components such as `withAuthenticator` or `Auth` to handle user authentication in your web application.

## Functional Overview of the Login Code:

The provided code is an example of a login form in a web application that manages user authentication using AWS Amplify and AWS Cognito. Here's a functional explanation of the key parts of the code:

- The form collects email and password input from the user.
- When the user attempts to sign in, the `handleSignIn` function is invoked, which sends the login credentials to AWS Cognito for authentication.
- If the authentication is successful, the user is logged in, and the `isAuthenticated` status is set to `true`.
- If the authentication fails, an error message is displayed.
- The user can sign out by clicking on the "Sign out" button, which invokes the `handleSignOut` function.
- The form displays either the login form or a button to navigate to the registration page, depending on the authentication status of the user.

## Functional Overview of the Register Code:

1. **State Management:**
   - The component utilizes the `useState` hook to manage the form data (`formData`), authentication status (`isAuthenticated`), and error message (`errorMessage`).

2. **Form Handling:**
   - The `handleChange` function is called whenever there is a change in the input fields, updating the corresponding values in the `formData` state.

3. **Form Submission:**
   - The `onSubmit` function handles the form submission.
   - It validates the input fields (email, password, repeat password) and displays an error message if they are empty or if the passwords don't match.
   - If the input is valid, it calls the AWS Amplify `Auth.signUp` method to register the user with AWS Cognito.
   - Upon successful registration, it stores the email and password in the `AuthContext` using the `setAuthCredentials` function.
   - It then navigates the user to the email confirmation page (`/confirm-email`), passing the email and username as parameters.

4. **User Authentication:**
   - The `handleSignOut` function allows users to sign out by calling the AWS Amplify `Auth.signOut` method.
   - The `useEffect` hook is used to check the authentication status (`currentAuthenticatedUser`) on component mount. If the user is authenticated, `isAuthenticated` is set to `true`.

5. **API Call:**
   - The `testFunc` function makes an asynchronous API call to `https://zuak8serw5.execute-api.eu-north-1.amazonaws.com/dev/CreateStripeAccount` with specified user email and ID.
   - It handles the response and redirects the user to the received URL.

6. **Rendering:**
   - The component renders different content based on the authentication status:
     - If the user is authenticated, it displays a "Sign out" button.
     - If the user is not authenticated, it renders the registration form.
   
7. **Input Fields:**
   - The registration form includes fields for username, email, password, and repeat password.
   - It also includes a link to the login page for users who already have an account.

### Conclusion:

The provided code demonstrates how to create a registration form and handle user registration using AWS Cognito and AWS Amplify in a web application. It showcases form validation, user authentication, API integration, and navigation functionalities. Developers can customize and extend this code to suit the specific requirements of their web applications.