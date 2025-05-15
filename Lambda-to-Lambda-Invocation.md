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
  const name = event.name || "Guest";
  return {
    statusCode: 200,
    body: `Hello, ${name}!`
  };
};
```