## BuildingInstitute

****
### GET `/api/buildinginstitute`
Get a list of all buildingInstitutes

**Response:**
```json
[
    {
        "buildingId": 0,
        "id": 0,
        "instituteId": 0
    },
    {
        "buildingId": 0,
        "id": 0,
        "instituteId": 0
    }
]
```
**HTTP-statuses:** 500, 400, 200



****

### GET `/api/buildinginstitute/{id}`
Get a certain buildinginstitute by id

**Requested pathvariable:**
```properties
id=[integer]
```

**Response:**
```json
{
    "buildingId": 0,
    "id": 0,
    "instituteId": 0
}
```
**HTTP-statuses:** 500, 400, 200



****

### POST `/api/admin/buildinginstitute`
Create a new buildingInstitute


**Requested body:**
```json
{
    "buildingId": 0,
    "instituteId": 0
}
```

**Response:**
```json
{
    "buildingId": 0,
    "id": 0,
    "instituteId": 0
}
```

**HTTP-statuses:** 500, 400, 401, 201



****

### PUT `/api/admin/buildinginstitute/{id}`
Update a certain buldinginstitute by id

**Requested pathvariable:**
```properties
id=[integer]
```

**Requested body:**
```json
{
    "buildingId": 0,
    "id": 0,
    "instituteId": 0
}
```

**Response:**
```json
{
    "buildingId": 0,
    "id": 0,
    "instituteId": 0
}
```
**HTTP-statuses:** 500, 400, 401, 201



****

### DELETE `/api/admin/buildinginstitute/{id}`
Delete a certain buildingInstitute by id

**Requested pathvariable:**
```properties
id=[integer]
```

**HTTP-statuses:** 500, 400, 401, 204


