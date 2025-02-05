In order to implement reservations with delayed payments we need clear information on the current reservation (Booking) system:

Where are reservations managed currently?
- Booking table in DynamoDB, managed in the frontend through the host dashboard

How is availability displayed and selected?
- Through backend AWS, API endpoints linked to Lambda Functions that retrieve information

What kind of database setup?
- Lambda connected to DynamoDB and sent to frontend through APIGateway

How does user authentication work?
- Cognito, all user info is stored within Cognito records.

Where is data currently stored?
- DynamoDB for records, S3 for pictures related to properties Connected through links.

What APIs are already in place?
API's for retrieving:
	Property listings
	User records
	Booking information

