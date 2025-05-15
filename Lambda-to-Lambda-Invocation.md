# Lambda-to-Lambda Invocation

This guide explains how to call (invoke) one AWS Lambda function from another using the **AWS SDK for JavaScript (v3)**.  
This is useful when you want to reuse logic (like email sending) across multiple services without duplicating code.

---

## 📦 Prerequisites

Make sure you have installed the Lambda client package:

```bash
npm install @aws-sdk/client-lambda
