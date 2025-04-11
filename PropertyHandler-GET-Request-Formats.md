## Get active properties (filtered by type)

`URL: https://wkmwpwurbc.execute-api.eu-north-1.amazonaws.com/default/property/bookingEngine/byType`
```json
{
    "method": "GET",
    "body": { "type": "The actual property type." }
}
```

## Get active properties (not filtered by type)

`URL: https://wkmwpwurbc.execute-api.eu-north-1.amazonaws.com/default/property/bookingEngine/all`
```json
{
    "method": "GET"
}
```

## Get active properties from a host (filtered by host id)

`URL: https://wkmwpwurbc.execute-api.eu-north-1.amazonaws.com/default/property/bookingEngine/byHostId`
```json
{
    "method": "GET",
    "body": { "hostId": "The actual host id."
}
```

## Get active properties (filtered by a set of given property ids)

`URL: https://wkmwpwurbc.execute-api.eu-north-1.amazonaws.com/default/property/bookingEngine/set`
```json
{
    "method": "GET",
    "body": { "properties": ["The first property id.", "The second property id." "Continue like this with all your property ids."]
}
```

## Get active property details (filtered by property id)

`URL: https://wkmwpwurbc.execute-api.eu-north-1.amazonaws.com/default/property/bookingEngine/listingDetails`
```json
{
    "method": "GET",
    "body": { "property": "The actual property id." }
}
```

## Get all your own properties (filtered by Authorization header (AccessToken))

`URL: https://wkmwpwurbc.execute-api.eu-north-1.amazonaws.com/default/property/hostDashboard/all`
```json
{
    "method": "GET",
    "headers": {
        "Authorization": "String"
    }
}
```

## Get property details (filtered by property id and Authorization header)

`URL: https://wkmwpwurbc.execute-api.eu-north-1.amazonaws.com/default/property/hostDashboard/single`
```json
{
    "method": "GET",
    "headers": {
        "Authorization": "String"
    },
    "body": { "property": "The actual property id." }
}
```