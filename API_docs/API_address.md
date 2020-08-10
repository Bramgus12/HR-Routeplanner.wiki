## Address

### GET `/api/address`
Get a list of all addresses.

**Response:**
```json
[
    {
        "id": 0,
        "street": "string",
        "number": 0,
        "city": "string",
        "postal": "string",
        "addition": "string"
    },
    {
        "id": 0,
        "street": "string",
        "number": 0,
        "city": "string",
        "postal": "string",
        "addition": "string"
    }
]
```

    
**HTTP-statuses:** 500, 400, 200

****

### GET `/api/address/{id}`
Get a certain address.

**Requested pathvariable:**
```properties
id=[integer]
```

**Response:**
```json
{
    "id": 0,
    "street": "string", 
    "number": 0,
    "city": "string",
    "postal": "string",
    "addition": "string"
}
```
    
**HTTP-statuses:** 500, 400, 200



****

### GET `/api/address/building`
Get and address by buildingname.

**Requested parameter:**
```properties
name=[string]
```
**Response**

```json
{
    "id": 0,
    "street": "string", 
    "number": 0,
    "city": "string",
    "postal": "string",
    "addition": "string"
}
```
**HTTP-statuses:** 500, 400, 200



****

### GET `/api/address/room`

Get an address by roomcode.

**Requsted parameter:**
```properties
code=[string]
```

**Response**
```json
{
    "id": 0,
    "street": "string", 
    "number": 0,
    "city": "string",
    "postal": "string",
    "addition": "string"
}
```
**HTTP-statuses:** 500, 400, 200



****

### POST `/api/admin/address`
Create a new address.
 
**Requested body:**

```json
{
    "street": "string", 
    "number": 0,
    "city": "string",
    "postal": "string",
    "addition": "string"
}
```
    
**Response:**

```json
{
    "id": 0,
    "street": "string", 
    "number": 0,
    "city": "string",
    "postal": "string",
    "addition": "string"
}
```
    
**HTTP-statuses:** 500, 400, 401, 201



****

### DELETE `/api/admin/address/{id}`
Delete an address by id.

**Requested pathvariable:**
```properties
id=[integer]
```

**HTTP-statuses:** 500, 400, 401, 204



****

### PUT `/api/admin/address/{id}`
Update a certain address.

**Requested pathvariable:**
```properties
id=[integer]
```

**Requested body:**

```json
{
    "id": 0,
    "street": "string", 
    "number": 0,
    "city": "string",
    "postal": "string",
    "addition": "string"
}
```
 

**Response:**

```json
{
    "id": 0,
    "street": "string", 
    "number": 0,
    "city": "string",
    "postal": "string",
    "addition": "string"

}
```
    
**HTTP-statuses:** 500, 400, 401, 201

