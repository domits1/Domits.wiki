App user profile management

For user profile management we use Amplify version 6. We have a file named AuthContext. Within this file there is a function checkAuth. This function returns the currently logged in user and the corresponding data. To use authentication features import the function needed from the auth object like this for example "import { fetchUserAttributes, getCurrentUser } from '@aws-amplify/auth';"

