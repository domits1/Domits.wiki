
1. User (Abstract Entity)
Attributes:

* user_id (PK)

* email

* password

* first_name

* last_name

* phone_number

* role (Host or Guest)

* created_at





2. Host Account (Sub-Entity of User)
Attributes:

* host_id (PK, FK from User)

* business_name

* business_description

* profile_picture

* contact_email

* contact_phone

* verified (boolean, if host is verified)

* created_at

* updated_at

Relationships:

* A Host can have many Properties (1-to-many relationship).




3. Guest Account (Sub-Entity of User)
Attributes:

* guest_id (PK, FK from User)

* preferred_language

* profile_picture

* payment_info

* created_at

* updated_at

Relationships:

* A Guest can make many Bookings (1-to-many relationship).



4. Property (Offered by Host)
* Attributes:

* property_id (PK)

* host_id (FK from Host Account)

* property_name

* address

* city

* country

* description

* price_per_night

* max_guests

* available_from

* available_to

* is_active (boolean, if the property is available for booking)

* created_at

* updated_at

Relationships:

* A Property belongs to one Host (many-to-1 relationship).

* A Property can have many Bookings (1-to-many relationship).



5. Booking
* Attributes:

* booking_id (PK)

* guest_id (FK from Guest Account)

* property_id (FK from Property)

* check_in_date

* check_out_date

* number_of_guests

* total_price

* payment_status (e.g., Paid, Pending, Failed)

* created_at

* updated_at

Relationships:

* A Booking belongs to one Guest (many-to-1 relationship).

* A Booking is for one Property (many-to-1 relationship).



6. Review
* Attributes:

* review_id (PK)

* guest_id (FK from Guest Account)

* property_id (FK from Property)

* rating (1-5 scale)

* comment

* created_at

* updated_at

Relationships:

* A Review belongs to one Guest (many-to-1 relationship).

* A Review is for one Property (many-to-1 relationship).



7. Availability
* Attributes:

* availability_id (PK)

* property_id (FK from Property)

* available_date

* is_available (boolean, indicating availability)

Relationships:

* A Property can have many Availability records (1-to-many relationship).


Explanation:
* User is an abstract entity that holds basic user information (email, name, etc.). Both Host and Guest inherit from the User class.

* Host manages Properties that are available for booking.

* Guest makes Bookings for Properties.

* Review is associated with a Guest and a Property for feedback on the stay.

* Booking is tied to a Guest and a Property, with information like check-in/check-out dates and price.

* Payment is linked to a Booking, where payments are made for the booked property.

* Availability keeps track of when a Property is available for guests.

# Class diagram
...


# Sequence diagram
...

# Others

* Domain model
* https://en.wikipedia.org/wiki/Domain_model
* Draw.io Domain model: https://app.diagrams.net/#G1NjZvK_CstN4vQh0772Or8JxB5WdBZP4v#%7B%22pageId%22%3A%22-ARalyZ9DiAXgZeRL7EP%22%7D