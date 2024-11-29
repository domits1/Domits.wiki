[Overview all HTTP Status codes](https://github.com/domits1/Domits/issues/834)

# Example 404

# Purpose
When a user tries to visit a certain page that either does not exist or has been deleted recently, the browser tends to only load the navbar and the footer. This could cause confusion to the user and perhaps worsening their user experience.

To actually show relevant information to the user about the non-existing page, I decided to make a separate page that aims to inform the user about what went wrong and also redirecting them to the homepage.

# Approach
![image](https://github.com/user-attachments/assets/644b28c8-6e4f-4028-90ce-09ae66667ddd)

The approach is rather simple: I created a new path within Domits/web/src/App.js where I use '*' (regular expression) as the URL for the path, so that every non-existing URL path leads to this component.

This component is located at: Domits/web/src/components/error/404NotFound.js