# Introduction
In this research, we'll walk through the steps to create chat functionality in a React application using JavaScript/Typescript.

## Should we use Javascript or Typescript?

For Domits , I would prefer JavaScript over TypeScript for several reasons:

* **Familiarity:** The team may have more experience with JavaScript, making development faster and more efficient.
* **Project Requirements:** TypeScript's static typing might not be necessary for this project, the codebase is using the graphQL syntax for database interaction.
* **Community Support:** JavaScript has been around for a long time and has a vast ecosystem of libraries and resources readily available.
* **Less Complexity:** TypeScript adds complexity to the project, especially for developers who are not familiar with it. JavaScript keeps the codebase simpler and easier to understand for everyone involved.

However, if the Domits requirements would ever change or if TypeScript becomes more suitable as the project grows, we can always consider migrating to TypeScript in the future.

## using Existing Components from Mostpros
Mostpros has most of the components or functionality developed, we could try to integrate their work into the project.<br> We could try to do the following:

### Step 1: Assess Compatibility (becomes later the assessment itself)
Ensure that the components developed by Mostpros are compatible with the Domits architecture and requirements. Review their codebase to understand how their components work and how they can be integrated into your project.

### Step 2: Install Dependencies
Ensure you have the necessary dependencies installed in Domits. for example, we are using AWS Amplify for backend services. we should install the dependencies needed for the chat functionality. but we should also make sure that those dependencies are not restircted to only typescript

### Step 3: convert the typescript components to Javascript
convert the components for the chat functionality. we can use the provided components in the mostpros repository ChatMain.js, ChatBackend.js, and JoinChat.js. Ensure these components are placed in appropriate directories within your project.