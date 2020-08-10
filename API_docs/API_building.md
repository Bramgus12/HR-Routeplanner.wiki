## Building
### GET `/api/building`
Gives you a list of all buildings.

**Response:**

``` json
[
    {
        "id": 0,
        "address_id": 0,
        "name": "string"
    },
    {
        "id": 0,
        "address_id": 0,
        "name": "String"
    }
]
```

**HTTP-statuses:** 500, 400, 200



****
    
### GET `/api/building/{id}`
Get a specific building.

**Requested pathvariable:**
```properties
id=[integer]
```

**Response:**
``` json
{
    "id": 0,
    "address_id": 0,
    "name": "string"
}
``` 
**HTTP-statuses:** 500, 400, 200

