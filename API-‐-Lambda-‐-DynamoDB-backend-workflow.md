# Lambda Template

## js vs mjs
In lambda functions the default is js not module JS.
You should be aware of the difference between .mjs and .js. The code-syntax and import/exports differ slightly between the two.

MJS vs Js | Syntax | Works in Lambda? | Requirements
| -- | -- | -- | --
CommonJS | require() / module.exports | ✅ Always | None — default (CommonJS)
MJS | import / export | ✅ Yes | "type": "module" or .mjs file


## Layered logic explained
  ### Typical flow:
  API Gateway → handler → router → controller → service → data

  ### Handler
  The entry point is the handler, this is the entry point for all API-calls.
  Responsible for receiving the event, initiating data validation, and passing the request to further processing.
  Data validation

  ### Router
  The router directs the request to the correct controller/service, based on the URL path or HTTP method.

  ### Controller
  Combines all the relevant service logic or functions based on the specific use case.

  ### Service
  The place for core business logic, responsible for the actual logic needed to fulfil the request.
  example; data-processing, calculations etc.

  ### Data
  The repository layer is responsible for the data processing in and out of the database.

![image](https://github.com/user-attachments/assets/399cf899-bdc4-4fdf-b9e8-217bea5c2677)

## Example repository

either use the template:

https://github.com/domits1/lambda-template

1. Create a branch from above repo
2. Once finished with the code, compress zip the repo
3. publish the repo to aws

or use an example setup:

![image](https://github.com/user-attachments/assets/5125b396-8abd-4fa3-af01-0a1b375b9878)
