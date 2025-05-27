```mermaid
sequenceDiagram
participant index.js
participant controller
participant business
participant data
participant mapping

index.js ->> controller: getByPropertyType(event)
activate controller

controller ->> business: getByPropertyType(type)
deactivate controller
activate business

business ->> data: getPropertyType(type)
deactivate business
activate data

data -->> business: Returns type
deactivate data
activate business

business ->> business: Confirm type exists

business ->> data: getByPropertyType(type)
deactivate business
activate data

data ->> mapping: mapToProperty(property)
deactivate data
activate mapping

mapping ->> data: Returns Property
deactivate mapping
activate data

data -->> business: Returns Property[]
deactivate data
activate business

business -->> controller: Returns Property[]
deactivate business
activate controller

controller -->> index.js: Responds with status code 200 and Property[]
deactivate controller

```
Copy + paste the code below into: https://www.mermaidflow.app/editor
```
sequenceDiagram
participant index.js
participant controller
participant business
participant data
participant mapping

index.js ->> controller: getByPropertyType(event)
activate controller

controller ->> business: getByPropertyType(type)
deactivate controller
activate business

business ->> data: getPropertyType(type)
deactivate business
activate data

data -->> business: Returns type
deactivate data
activate business

business ->> business: Confirm type exists

business ->> data: getByPropertyType(type)
deactivate business
activate data

data ->> mapping: mapToProperty(property)
deactivate data
activate mapping

mapping ->> data: Returns Property
deactivate mapping
activate data

data -->> business: Returns Property[]
deactivate data
activate business

business -->> controller: Returns Property[]
deactivate business
activate controller

controller -->> index.js: Responds with status code 200 and Property[]
deactivate controller
```