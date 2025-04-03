Copy + paste the code below into this editor: https://www.mermaidflow.app/editor

    sequenceDiagram
    participant index.js
    participant controller
    participant authManager
    participant builder
    participant service
    participant repository

    index.js ->> controller: create(event)
    activate controller

    controller ->> authManager: authorizeHostRequest(accessToken)
    deactivate controller
    activate authManager

    authManager -->> controller: Returns userId
    deactivate authManager
    activate controller

    controller ->> builder: createPropertyObject(builder, body, userId)
    deactivate controller
    activate builder

    builder ->> builder: Adds attributes
    builder -->> controller: returns builder object
    deactivate builder
    activate controller

    controller ->> service: create(property)
    deactivate controller
    activate service

    service ->> repository: Validates given data
    deactivate service
    activate repository

    repository -->> service: Throws error when data is invalid
    deactivate repository
    activate service

    service ->> repository: create(property)
    deactivate service
    activate repository
    
    repository -->> service: Returns void
    deactivate repository
    activate service

    service -->> controller: Returns void
    deactivate service
    activate controller

    controller -->> index.js: Responds with status code 200 and "Property created."
    deactivate controller