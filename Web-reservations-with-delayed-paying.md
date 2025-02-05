In order to implement reservations with delayed payments we need clear information on the current reservation (Booking) system:

Where are reservations managed currently?
- Database: Reservations are stored in DynamoDB under the "Booking" table.
- Management: Managed through the Host Dashboard in the frontend (React).
- Status Handling: Currently, bookings are created only when payment is made, meaning there's no concept of "reserved" before payment (yet).

How is availability displayed and selected?
- Availability is managed via AWS Lambda functions.
- API Gateway provides endpoints that:

Retrieve available properties.
Check if a property is booked.
Prevent overlapping bookings.


💡 Existing Logic:

- A property is considered unavailable when a confirmed booking (status = "accepted") exists for the selected dates.
- Since reservations without payment don’t exist yet, the system does not currently handle status = "reserved".

What kind of database setup?
- Primary Database: DynamoDB (NoSQL, schema-less).
- Connected via AWS Lambda, which processes requests and interacts with the database.
- Data flows through API Gateway before reaching the frontend.

💡 Key Implication for Reservations:

- Since DynamoDB does not enforce schemas, we can introduce a reserved status and expiration logic without structural changes.

How does user authentication work?
- Authentication is managed via AWS Cognito.
- User information is not stored in DynamoDB but within Cognito user records. ✅ APIs exist to fetch user details when needed.
- Each reservation is linked to a GuestID (Cognito user ID).

💡 Key Implication for Reservations:

- Since guest details come from Cognito, we must ensure the new reservation system continues linking reservations to the correct GuestID.
- This also means we may need to query Cognito when displaying reservation details

Where is data currently stored?
- DynamoDB for booking records.
- S3 for property images, linked via URLs in the database.

💡 Key Implication for Reservations:

- No changes needed for how property data (images, descriptions) is stored.
- However, we must ensure availability logic updates properly when a property is reserved.

What APIs are already in place?
API's for retrieving:
	- Property listings
	- User records
	- Booking information

