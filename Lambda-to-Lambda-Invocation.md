# Lambda-to-Lambda Invocation

This guide explains how to call (invoke) one AWS Lambda function from another using the **AWS SDK for JavaScript (v3)**.  
This is useful when you want to reuse logic (like email sending) across multiple services without duplicating code.

---

## 📦 Prerequisites

If you're building your Lambda function locally, make sure to install the Lambda client SDK:

```bash
npm install @aws-sdk/client-lambda
```

If you're editing your Lambda directly in the AWS Console (inline editor), you don’t need to (and can't) install this package, since the environment doesn't support adding external dependencies.

## 📘 Simple Example
Imagine you have a Lambda function called HelloService that simply returns a greeting. You want to call this function from another Lambda.

## HelloService:
```js
export const handler = async (event) => {
  const name = event.name;
  return {
    statusCode: 200,
    body: `Hello, ${name}!`
  };
};
```
## Caller Lambda
```js
import { LambdaClient, InvokeCommand } from "@aws-sdk/client-lambda";

// 1. Create a LambdaClient with the correct region
const lambdaClient = new LambdaClient({ region: "eu-north-1" });

export const handler = async (event) => {
  // 2. Define the payload you want to send to the other Lambda
  const payload = {
    name: "Jack"
  };

  // 3. Create the command with the function name and payload
  const command = new InvokeCommand({
    FunctionName: "HelloService", // the name of the Lambda you want to call
    Payload: Buffer.from(JSON.stringify(payload)) // must be a Buffer
  });

  try {
    // 4. Send the command
    const response = await lambdaClient.send(command);

    // 5. Convert the returned payload back to JSON
    const responsePayload = JSON.parse(Buffer.from(response.Payload).toString());

    return {
      statusCode: 200,
      body: JSON.stringify({ message: "Success", data: responsePayload })
    };
  } catch (error) {
    console.error("Error invoking HelloService:", error);
    return {
      statusCode: 500,
      body: JSON.stringify({ message: "Failed to invoke function" })
    };
  }
};
```
## 🧠 What’s Happening?

| Step                | Explanation                                                                 |
|---------------------|------------------------------------------------------------------------------|
| 1. `LambdaClient`   | You create a client that can send requests to other Lambda functions.        |
| 2. `Payload`        | This is the input you're sending to the target Lambda function. It's similar to the `event` object every Lambda receives. |
| 3. `InvokeCommand`  | This constructs the "request" to invoke another Lambda, including the function name and the payload. |
| 4. `send()`         | This sends the request and waits for the response from the other Lambda.     |
| 5. `response.Payload` | You read the response. Note: this comes back as a `Buffer`, so you must convert it to a string and then parse it as JSON. |

### 🛑 Important Notes

- Make sure the **Lambda function you’re invoking actually exists**, and that the **function name** is spelled correctly.

- The **IAM role of the calling Lambda** must have permission to invoke the other function using the `lambda:InvokeFunction` action.

