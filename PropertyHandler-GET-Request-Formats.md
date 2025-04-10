## Get active properties (not filtered by type)
```json
{
    "method": "GET"
}
```

## Get active properties (filtered by type)

`Add '?type="String"' to the end of the request Url (and replace "String" with the actual type)`

```json
{
    "method": "GET"
}
```

## Get active properties from a host

`Add '?hostId="String"' to the end of the request Url (and replace "String" with the actual host id)`

```json
{
    "method": "GET"
}
```

## Get all your own properties

`Add '?ownedProperties="String"' to the end of the request Url (and replace "String" with actual the host id)`

```json
{
    "method": "GET",
    "headers": {
        "Authorization": "String"
    }
}
```
(This queryStringParameter is only used to easily filter the requested GET method without making another api resource)

## Get property details (filtered by property id)

`Add '?property="String"' to the end of the request Url (and replace "String" with the actual property id)`

```json
{
    "method": "GET"
}
```