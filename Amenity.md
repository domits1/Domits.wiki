# Property Amenity
<!-- TOC -->
* [Property Amenity](#property-amenity)
  * [The class diagram](#the-class-diagram)
    * [property-amenity-and-category-develop](#property-amenity-and-category-develop)
    * [property-amenity-develop](#property-amenity-develop)
<!-- TOC -->
## The class diagram

[See the overarching class diagram here](https://github.com/domits1/Domits/wiki/Property-Class-Diagram-MermaidFlow)


```mermaid
    classDiagram

    class property {
        +string id
        +string hostId
        +string title
        +string subtitle
        +string description
        +number guestCapacity
        +number registrationNumber
        +boolean status
        +number createdAt
        +number updatedAt
    }
    class property_amenity {
        +string id
        +string property_id
        +string amenityId
    }

    class property_amenity_and_category {
        +string id
        +string category
        +string amenity
    }

    class property_amenities {
        +string amenity
    }

    class property_amenity_categories {
        +string category
    }


    property --> "*" property_amenity
    property_amenity --> "1" property_amenity_and_category
    property_amenity_and_category --> "1" property_amenities
    property_amenity_and_category --> "1" property_amenity_categories
```


### property-amenity-and-category-develop
This contains all base amenities and their category and their ecoscore.

### property-amenity-develop
This is basically a join table, whereby the amenities are linked by ID to the ID of a property. Every individual property has its own amenities therefore. And all have a unique line in this table.