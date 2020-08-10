## Institute

****

### GET `/api/institute`
Gives you a list of all Institutes.

**Response:**
``` json
[
    {
        "id": 0,
        "name": "String"
    },
    {
        "id": 0,
        "name": "String"
    }
]
```
    
**HTTP-statuses:** 500, 400, 200



****
    
### GET `/api/institute/{id}`
Get a specific institute by ID.

**Requested pathvariable:**
```properties
id=[integer]
```

**Response:**
``` json
{
    "id": 0,
    "name": "String"
}
```
    
**HTTP-statuses:** 500, 400, 200



****

### POST `/api/admin/institute`
Add/Create a new Institute.



**Requested body:**
``` json
{
    "name": "String"
} 
```

**Response:**
``` json
{
    "id": "Integer",
    "name": "String"
}
```
    
**HTTP-statuses:** 500, 400, 401, 201



****

### DELETE `/api/admin/institute/{id}`
Delete an Institute by id.

**Requested pathvariable:**
```properties
id=[integer]
```

**HTTP-statuses:** 500, 400, 401, 204



****

### PUT `/api/admin/institute/{id}`
Update an institute.

**Requested pathvariable:**
```properties
id=[integer]
```

**Requested body:**

``` json
{
    "id": "Integer",
    "name": "String"
}
```
    
**Response**

``` json
{
    "id": "Integer",
    "name": "String"
}
```
    
**HTTP-statuses:** 500, 400, 401, 201



****
