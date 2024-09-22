Web host experience
* [Milestone Web: Host Experience (Onboarding + Dashboard)](https://github.com/domits1/Domits/milestone/23)
* [Presentation Host Experience](https://docs.google.com/presentation/d/1NIZQ7X8giOzk5wkWEvBG1_sGyK3YzuYSIi7yqPX7v-M/)

# Host Dashboard
This is the default page for hosts where they can see the 3 most recent accommodations listed if any, together with a small overview of the personal details of the host.

# Host Calendar
This component is used for editing the availabilities of the accommodations listed by the host, the host has to decide first which accommodation to edit the dates for, if the host has not listed any accommodations yet, the component will notify the host by displaying a message.

# Host Reservations
This component displays an overview of the incoming bookings by guests:
- (Old) Hosts need to decide whether they want to accept or deny the booking requests
- (Current) Booking request are accepted by default

The hosts can also filter the booking requests by its date and the price that the guest had paid.

# Host Onboarding
The host onboarding process is where they can list their accommodation by providing all the details and specifications of their targeted accommodation, here below is how it works:

![image](https://github.com/user-attachments/assets/3edeb46f-793f-4dbf-b355-2893148f7495)

Good to know:
* Normal accommoations, Boat and Camper all have distinct attributes and therefore they have a different object structures saved in DynamoDB
* (Step 3) For the boat type accommodations, the host needs to provide the name of the harbour instead of the street and postal code.
* (Step 5) Boats and Campers share the same amenities with normal accommodations, but they have their own unique amenities added on top.
* (Step 8) For boats and campers: hosts need to specify its specifications for the sake of clarity and safety reasons, see: https://github.com/domits1/Domits/issues/182#issuecomment-2340551611
* (Step 9) To enable cleaning fee, hosts need to use the checkbox located at amenities (Step 5) -> Extra Services, this should be changed in the future
* (Step 10) Providing availabilities is optional, but the accommodation will be marked as draft by default because otherwise the guests cannot make any bookings. Additionally, the accommodation will also be marked as drafted if the host does not have a linked stripe account for payments.
* To reassure the hosts, there is also a complete overview page where they can see the details they provided before they submit the listing.

# Host Listing
This component is where the hosts can manage their accommodations, the accommodations are separated by 2 categories: Live and Drafted, the difference is that drafted listings are not displayed on the homepage so that the guests cannot make bookings with it. These are the functionalities at the moment:
1. Edit accommodation: Sends the host to the same component that the Host onboarding process used but with all forms filled in
2. Delete accommodation: Deletes the accommodation object along with its images from the DynamoDB and S3
3. Set Live/Drafted: Live accommodations can be set as drafted and vice versa