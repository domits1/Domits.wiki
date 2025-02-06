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



new possible Lambda function for creating accommodations including columns for expiry dates for reservations (To be tested):

```
import AWS from "aws-sdk";
import { v4 as uuidv4 } from "uuid";

const dynamoDb = new AWS.DynamoDB.DocumentClient();
const s3 = new AWS.S3();

const TABLE_NAME = "Accommodation";
const BUCKET_NAME = "accommodation";

export const handler = async (event) => {
    try {
        console.log("Received event:", JSON.stringify(event, null, 2));

        let requestBody;
        if (typeof event === "string") {
            try {
                requestBody = JSON.parse(event);
            } catch (parseError) {
                console.error("Error parsing JSON:", parseError.message);
                return {
                    statusCode: 400,
                    body: JSON.stringify({
                        message: "Invalid JSON in request body",
                        error: parseError.message,
                    }),
                };
            }
        } else if (typeof event === "object" && event !== null) {
            requestBody = event;
        } else {
            return {
                statusCode: 400,
                body: JSON.stringify({ message: "Request body is undefined or empty." }),
            };
        }

        if (!requestBody.Title || !requestBody.OwnerId) {
            return {
                statusCode: 400,
                body: JSON.stringify({ message: "Missing required fields: Title or OwnerId" }),
            };
        }

        // Assign payment deadlines (use provided values or defaults)
        requestBody.PaymentDeadlineAfterBooking = requestBody.PaymentDeadlineAfterBooking || 24; // Default: 24 hours
        requestBody.PaymentDeadlineBeforeCheckIn = requestBody.PaymentDeadlineBeforeCheckIn || 48; // Default: 48 hours

        await uploadPicturesToS3(requestBody.ID, requestBody.Images);
        await saveAccommodationToDynamoDB(requestBody);

        return {
            statusCode: 201,
            body: JSON.stringify({ message: "Accommodation created successfully" }),
        };
    } catch (error) {
        console.error("Error creating accommodation:", error);
        return {
            statusCode: 500,
            body: JSON.stringify({
                message: "Error creating accommodation",
                error: error.message || "An unknown error occurred",
            }),
        };
    }
};

async function uploadPicturesToS3(accommodationId, pictures) {
    console.log("Original pictures object:", pictures);

    const picturesArray = Object.entries(pictures).map(([key, url]) => {
        const extension = url.split('.').pop();
        return {
            data: url,
            extension: extension,
        };
    });

    console.log("Pictures array:", picturesArray);

    const pictureUrls = [];

    for (const picture of picturesArray) {
        const pictureId = uuidv4();
        const pictureKey = `images/${accommodationId}/${pictureId}.${picture.extension}`;

        const params = {
            Bucket: BUCKET_NAME,
            Key: pictureKey,
            Body: Buffer.from(picture.data, "base64"),
            ContentType: `image/${picture.extension}`,
        };

        try {
            console.log("Uploading picture:", params);
            await s3.upload(params).promise();
            const pictureUrl = `https://${BUCKET_NAME}.s3.amazonaws.com/${pictureKey}`;
            pictureUrls.push(pictureUrl);
        } catch (error) {
            console.error("Error uploading picture to S3:", error);
            throw new Error("Failed to upload pictures");
        }
    }

    return pictureUrls;
}

async function saveAccommodationToDynamoDB(accommodation) {
    const params = {
        TableName: TABLE_NAME,
        Item: accommodation,
    };

    try {
        await dynamoDb.put(params).promise();
    } catch (error) {
        console.error("Error saving accommodation to DynamoDB:", error);
        throw new Error("Failed to save accommodation");
    }
}
```

