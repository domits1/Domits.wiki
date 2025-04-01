```json
{
    "headers": {
        "Authorization": "String",
        "Content-Type": "String"
    },
    "body": {
        "property": {
            "id": "String",
            "hostId": "String",
            "title": "String",
            "subtitle": "String",
            "description": "String",
            "guestCapacity": "Number",
            "registrationNumber": "String",
            "status": "String",
            "createdAt": "Number",
            "updatedAt": "Number"
        },
        "propertyAmenities": [
            {
                "id": "String",
                "property_id": "String",
                "amenityId": "String"
            }
        ],
        "propertyAvailability": [
            {
                "property_id": "String",
                "availableStartDate": "Number",
                "availableEndDate": "Number"
            }
        ],
        "propertyAvailabilityRestrictions": [
            {
                "id": "String",
                "property_id": "String",
                "restriction": "String",
                "value": "Number"
            }
        ],
        "propertyCheckIn": {
            "property_id": "String",
            "checkIn": {
                "from": "Number",
                "till": "Number"
            },
            "checkOut": {
                "from": "Number",
                "till": "Number"
            }
        },
        "propertyGeneralDetails": [
            {
                "id": "String",
                "property_id": "String",
                "detail": "String",
                "value": "Number"
            }
        ],
        "propertyLocation": {
            "property_id": "String",
            "country": "String",
            "city": "String",
            "street": "String",
            "houseNumber": "Number",
            "houseNumberExtension": "String",
            "postalCode": "String"
        },
        "propertyPricing": {
            "property_id": "String",
            "roomRate": "Number",
            "cleaning": "Number",
            "service": "Number"
        },
        "propertyRules": [
            {
                "property_id": "String",
                "rule": "String",
                "value": "Boolean"
            }
        ],
        "propertyType": {
            "property_id": "String",
            "property_type": "String",
            "spaceType": "String"
        },
        "propertyImages": [
            {
                "property_id": "String",
                "key": "String"
            }
        ],
        "propertyTechnicalDetails": {
            "property_id": "String",
            "length": "Number",
            "height": "Number",
            "fuelConsumption": "Number",
            "speed": "Number",
            "renovationYear": "Number",
            "transmission": "String",
            "generalPeriodicInspection": "Number",
            "fourWheelDrive": "Boolean"
        }
    }
}
```