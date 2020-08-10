## Users 

***

* ID will be auto-assigned by the database.
* The password will be encrypted after posting it. No way to get the password back after encrypring.
* Authority should be either `"ROLE_USER"` or `"ROLE_ADMIN"`.
* Enabled has to be true. Otherwise he may have the role but still can't do anything other in the API than GET requests.
* Only people with role `"ADMIN"` are able to use these functions.

***

### GET `/api/users`

Get a list of all users

**Response:**

``` json
[
    {
        "id": 0,
        "user_name": "string",
        "password": "string",
        "authority": "string",
        "enabled": true
    },
    {
        "id": 0,
        "user_name": "string",
        "password": "string",
        "authority": "string",
        "enabled": true
    }
]
```

**HTTP-statuses:** 500, 400, 401, 200



***

### POST `/api/users`

Create a new user

**Requested body:**
```json
{
    "user_name": "string",
    "password": "string",
    "authority": "string",
    "enabled": true
}
```

**Response:**
```json
{
    "id": 0,
    "user_name": "string",
    "password": "string",
    "authority": "string",
    "enabled": true
}
```
**HTTP-statuses:** 500, 400, 401, 201



***

### PUT `/api/users/{id}`

Update a certain user with new credentials.

**Requested pathvariable:**
```properties
id=[integer]
```

**Requested body:**
```json
{
    "id": 0,
    "user_name": "string",
    "password": "string",
    "authority": "string",
    "enabled": true
}
```

**Response:**
```json
{
    "id": 0,
    "user_name": "string",
    "password": "string",
    "authority": "string",
    "enabled": true
}
```
**HTTP-statuses:** 400, 400, 401, 201



***

### DELETE `/api/users/{id}`

Delete a certain user.

**Requested pathvariable:**
```properties
id=[integer]
```

**HTTP-statuses:** 500, 400, 401, 204


