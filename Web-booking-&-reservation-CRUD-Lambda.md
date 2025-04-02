# Core functionality
...

# Security
...

# Design pattern
...

# Architectural pattern
...

# Class diagram
![ReservationsCRUD drawio](https://github.com/user-attachments/assets/a2d0b969-836d-4ee3-8931-6aedc80742be)

[Class Diagram Edit Link](https://drive.google.com/file/d/1R07G2hYAxQhD3D1YhsxFvE4A0kERSELc/view?usp=sharing)
(To edit the Class Diagram, click the link and click: "Open With -> draw.io")

# Sequence diagram
...
# Request formats
POST Request example:
```
{
  "httpMethod": "POST",
  "headers": {
    "Authorization": "token!"
  },
  "identifiers": {
    "property_Id": "123456",
    "guest_Id": "0f5cc159-c8b2-48f3-bf75-114a10a1d6b3"
  },
  "general": {
    "guests": 3,
    "latePayment": false,
    "status": "Paid",
    "arrivalDate": 1741353124893,
    "departureDate": 1741353124894
  },
  "tax": {
    "tourism": 3
  }
}
```