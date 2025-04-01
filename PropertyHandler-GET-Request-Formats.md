## Get active properties (not filtered by type)
```json
{
    "method": "GET"
}
```

## Get active properties (filtered by type)
```json
{
    "method": "GET",
    "queryStringParameters": {
        "type": "String"
    }
}
```

## Get active properties from a host
```json
{
    "method": "GET",
    "queryStringParameters": {
        "hostId": "String"
    }
}
```

## Get all properties from a host
```json
{
    "method": "GET",
    "headers": {
        "Authorization": "String"
    }
}
```

## Get property details (filtered by property id)
```json
{
    "method": "GET",
    "queryStringParameters": {
        "property": "String"
    }
}
```