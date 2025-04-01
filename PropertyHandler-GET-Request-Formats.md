## Get active properties (not filtered by type)
```json
{
    "method": "GET"
}
```

## Get active properties (filtered by type)
```json
### Add '?type="String"' to the end of the request Url (and replace "String" with the actual type)

{
    "method": "GET"
}
```

## Get active properties from a host
```json
### Add '?hostId="String"' to the end of the request Url (and replace "String" with the actual host id)

{
    "method": "GET"
}
```

## Get all your own properties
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
### Add '?property="String"' to the end of the request Url (and replace "String" with the actual property id)

{
    "method": "GET"
}
```