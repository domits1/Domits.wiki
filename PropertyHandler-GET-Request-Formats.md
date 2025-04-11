## Get active properties (filtered by type)

`URL: https://wkmwpwurbc.execute-api.eu-north-1.amazonaws.com/default/property/bookingEngine/byType?type=Boat`
```json
{
    "method": "GET"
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

`URL: https://wkmwpwurbc.execute-api.eu-north-1.amazonaws.com/default/property/bookingEngine/byHostId?hostId=123`
```json
{
    "method": "GET"
}
```

## Get active properties (filtered by a set of given property ids (maximum of 12 ids))

`URL: https://wkmwpwurbc.execute-api.eu-north-1.amazonaws.com/default/property/bookingEngine/set?properties=123,456,789`
```json
{
    "method": "GET"
}
```

## Get active property details (filtered by property id)

`URL: https://wkmwpwurbc.execute-api.eu-north-1.amazonaws.com/default/property/bookingEngine/listingDetails?property=123`
```json
{
    "method": "GET"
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

`URL: https://wkmwpwurbc.execute-api.eu-north-1.amazonaws.com/default/property/hostDashboard/single?property=123`
```json
{
    "method": "GET",
    "headers": {
        "Authorization": "String"
    }
}
```