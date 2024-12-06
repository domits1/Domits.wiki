Know the difference between .mjs and .js. The code is a tiny bit different between eachother.

# Lambda

Know the difference between .mjs and .js. The code is a tiny bit different between eachother.


## Lambda Premissions

### Step 1: Giving your lambda function an role
To give your lambda functions permissions it will have to assume a role
- Go to Lambda -> your Lambda function
- Select it and go to configurations
- Then under Permissions you will find your lambda function's role (if it does not exist create one)


### Step 2: Create custom policy
To give your lambda functions permissions you will have to create your own Custom Policy
- Go to IAM 
- Go to policies -> Create policy
- Here you can create your own custom policy 

#### Some things to keep in mind
1. try to keep te name of the policy related to the name of the lambda function
2. only give access to certain part of resources so try avoiding '*' and give the actual name of the table 'Accommodation'
3. You can use AWS Policy Simulator to validate policies.

### Step 3: Attach your Policy to an IAM Role
Attach the custom policy to the IAM role your Lambda function uses.

- Go to Roles in the IAM Console.
- Find the role associated with your Lambda function (or create a new one).
- Attach the custom policy by clicking Attach policies > Search for your policy > Select and attach.