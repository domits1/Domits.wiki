* APIs
* https://github.com/domits1/Domits/tree/main/docs/internal/apis
* [Visual roadmap API designing](https://roadmap.sh/api-design)
* https://aws.amazon.com/api-gateway/
* https://aws.amazon.com/appsync/
* https://aws.amazon.com/graphql/



# REST API IP Logging

## Steps to Enable IP Logging

### 1. Enable Access Logging
- Navigate to the **API Gateway Console**.
- Select your **REST API** from the list.
- Click on the **Stages** section in the left-hand menu.
- Choose the desired stage (e.g., `prod`, `dev`).
- Expand the **Logs/Tracing** section.
- Check the **Access logs** checkbox to enable logging.

### 2. Specify a Log Destination
- Use the log group **ApiLogging** as the destination.

### 3. Provide a Log Format
- Use the custom JSON log format to include the client IP address. 
  ```json
  {
    "requestId": "$context.requestId",
    "ip": "$context.identity.sourceIp",
    "requestTime": "$context.requestTime",
    "httpMethod": "$context.httpMethod",
    "resourcePath": "$context.resourcePath",
    "status": "$context.status"
  }

# HTTP API IP Logging

## Steps to Enable IP Logging

### 1. Enable Access Logging
- Go to the **API Gateway Console**.
- Select your **HTTP API** from the list.
- Navigate to the **Stages** section.
- Choose your stage (e.g., `$default`).
- Under the **Logging** section, enable **Access logging**.

### 2. Specify a Log Destination
- Use **CloudWatch Logs** as the destination.
- Ensure you configure an IAM role with the following permissions for API Gateway:
  - `logs:CreateLogGroup`
  - `logs:CreateLogStream`
  - `logs:PutLogEvents`
- Select **ApiLogging* in CloudWatch Logs for storing access logs.

### 3. Define a Log Format
- Use a JSON format to capture client IP details. Example:
  ```json
  {
    "requestId": "$context.requestId",
    "ip": "$context.http.sourceIp",
    "requestTime": "$context.time",
    "httpMethod": "$context.http.method",
    "path": "$context.http.path",
    "status": "$context.status"
  }
