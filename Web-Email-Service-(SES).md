Web Email System – SES Usage Guidelines

## **Purpose**
The EmailNotificationService is an AWS Lambda function designed to handle email delivery using AWS Simple Email Service (SES). It serves as a centralized, reusable service that can be invoked by other Lambda functions, eliminating the need to duplicate email logic across the codebase.

## **Name**
The name of the lambda function is : "EmailNotificationService".

## **Input Parameters**

The Lambda expects a JSON `body` with the following structure:

```json
{
  "toEmail": "recipient@example.com",
  "subject": "Email Subject",
  "body": "Plain text content of the email"
}
```
### Description of parameters:

- `toEmail` (string): The recipient’s email address (e.g., "user@example.com")
- `subject` (string): The subject of the email (e.g., "Booking Confirmation")
- `body` (string): The message content, in plain text.

All fields are required. If one or more fields are missing, the function returns an HTTP 400 error.

## **Example Usage from Another Lambda**
```js
import { LambdaClient, InvokeCommand } from "@aws-sdk/client-lambda";

const lambdaClient = new LambdaClient({ region: "eu-north-1" });

const payload = {
  body: {
    toEmail: "user@example.com",
    subject: "Booking Confirmation",
    body: "Your booking has been confirmed!"
  }
};

await lambdaClient.send(new InvokeCommand({
  FunctionName: "EmailNotificationService",
  Payload: JSON.stringify(payload),
}));

```
### Explanation:
- `LambdaClient`: This is the AWS SDK client used to call one Lambda function from another. You need to specify the AWS region where the target Lambda is deployed (in this case, "eu-north-1").

- `InvokeCommand`: This command is used to invoke a specific Lambda function. You pass in the name of the function and the payload (the data you want to send).

- `Payload`: This is the input data sent to the target Lambda function.
In this case, it must contain a body object that includes:

    - `toEmail`: The recipient's email address

    - `subject`: The email subject line

    - `body`: The email content (plain text or HTML)

- `JSON.stringify(payload)`: The payload must be a string when sending it via InvokeCommand. This ensures it’s correctly formatted for the receiving Lambda.

- `await lambdaClient.send(...)`: This sends the actual request to the EmailNotificationService Lambda. You can optionally handle or log the response afterward.

✅ Amazon SES Production Access
Our application now has production access for Amazon Simple Email Service (SES). This means:

Sending limit: 50,000 emails per day

Send rate: 14 emails per second

Region: Europe (Stockholm)

These settings are active immediately. You can check your current sending quota via:

The [Amazon SES console – Sending Statistics](https://console.aws.amazon.com/ses/home)

The GetSendQuota API

📌 Important Guidelines for Using Amazon SES
Please make sure to follow these guidelines to stay compliant and prevent issues with email delivery or account restrictions.

1. Compliance with Policies
Always comply with the [AWS Acceptable Use Policy](http://aws.amazon.com/aup/)

Review the [Amazon SES Service Terms](http://aws.amazon.com/serviceterms/) (see section on SES)

2. Email Quality
Send only to recipients who expect your emails

Do not send spam or unsolicited marketing emails

Follow [SES best practices](https://docs.aws.amazon.com/ses/latest/dg/best-practices.html)

3. Handling Bounces and Complaints
Set up a bounce and complaint handling process to monitor email delivery health

Docs: [Monitor Sending Activity](https://docs.aws.amazon.com/ses/latest/dg/monitor-sending-activity.html)

4. Mailbox Simulator for Testing
When testing your email system, use the [Amazon SES mailbox simulator](https://docs.aws.amazon.com/ses/latest/dg/send-an-email-from-console.html)
→ This avoids negative impact on your sender reputation.

5. Multiple Accounts (if applicable)
If using multiple SES accounts, separate them by email type (e.g., marketing vs. transactional).

See: [Using multiple SES accounts](https://docs.aws.amazon.com/ses/latest/DeveloperGuide/multiple-accounts.html)

6. Scaling
If you anticipate sending more than 50,000 emails/day or higher than 14 emails/second, request higher limits in advance:

[Request quota increase](https://docs.aws.amazon.com/ses/latest/dg/manage-sending-quotas-request-increase.html)

7. Pricing
You pay only for what you use – no contracts or minimum fees.

[View pricing](https://aws.amazon.com/ses/pricing/)

⚠️ Reminder
Failure to follow SES guidelines can result in:

Account throttling

Sending suspension

Removal of production access

Make sure to set up monitoring and bounce/complaint handling early in development.