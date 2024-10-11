Welcome to the Domits Wiki! This document serves as the central repository for all information related to the Domits codebase. Here, we maintain detailed documentation, installation guides, usage examples, and more to help both new and existing team members work effectively with the project.

# Getting Started with Domits

## Overview

Domits is a React project with several dependencies. Follow these steps to set up and run the project on your local machine.

## Prerequisites

Before you start, ensure you have [Node.js](https://nodejs.org/) installed on your machine.

## Installation

### Clone the Repository:

Open your terminal and run the following command to clone the develop branch of the Domits repository:

`git clone https://github.com/domits1/Domits.git

## Pre Backend Setup
Before you start the backend setup make sure you `delete` the `amplify` map in the Domits folder inside your code editor (VsCode/Intellij). After you have deleted this folder enter the web folder (through your code editor terminal): `cd web`. Inside your web folder there is also an amplify map you can `delete` this one too (just to be sure). 

## Backend Setup
### Our backend is cloud-based and uses AWS Amplify. To get the backend up and running on your system, follow these instructions:

Install the Amplify CLI globally with the following command (In your code editor terminal inside web folder):`npm install -g @aws-amplify/cli`
After installing the CLI, running `amplify -v` will return the version number. Use this to check if the install went well. Example of an output from a successful install: 12.10.1
Depending on whether you're working on the web app or the mobile app, navigate to the corresponding folder using **cd web**.

### Hint: Before running the upcoming command, ask for the login credentials to the Domits AWS account.

Ask for the login details to the Domits AWS account. Once you have the credentials, install the Amplify backend configuration using the following command: `amplify pull --appId d34jwd0sihmsus --envName develop` If this fails, try removing the folders named amplify and rerun the command.
You may also use the shortened version `amplify pull` if you already have the Amplify backend on your system. Note: After running amplify pull, the files may end up in /web instead of /web/src. If that is the case, move the relevant files (aws-exports.js and amplifyconfiguration.json) to the /web/src folder.

### For web developers:
Assuming you are currently in the base folder for the repository, navigate to the correct folder by running `cd web`.
Put the backend files on your system by running the pull command listed above.
Running step 2's command will prompt you to fill in some inputs:
* Choose your default editor: Select None.
* Choose the type of app that you're building: Javascript.
* What type of Javascript framework are you using: react
* Source directory path: src
* Distribution Directory Path: Leave this as it is(just click enter)
* Build Command: Leave this as it is. (just click enter)
* Start Command: Leave this as it is. (just click enter)
* Do you plan on modifying this backend: no


### Navigate to the Project Directory:
`cd domits`

Install Dependencies:
Run the following command to install the project dependencies:
`npm install`
This installs all the dependencies listed in the package.json file.

Run the Project
Now that you have cloned the repository and installed the dependencies, you can run the project using the following command:
`npm start`

This command starts the development server, and you can view the application in your web browser by navigating to http://localhost:3000.

## Additional Commands

### Build the Project:

npm run build


### Run Tests:
`npm test`

### Eject from Create React App:
`npm run eject`

## Development Environment
Node.js version: >=14.0.0* 
React version: ^18.2.0* 

Code Linting
npm run lint



