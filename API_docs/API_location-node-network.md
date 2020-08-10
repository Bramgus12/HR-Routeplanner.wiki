## LocationNodeNetwork

**LocationNodeNetwork is not stored in an SQL-Database. It is stored inside of a JSON file.**

****

### GET `/api/locationnodenetwork/{locationName}`
Get a certain locationNodeNetwork object by locationName.

**Requested pathvariable:**
```properties
locationname=[string]
```

**Response:**
``` json
{
    "locationName": "String",
    "nodes": [
        {
            "number": 0,
            "type": "String",
            "code": "String",
            "label": "String",
            "x": 0.0,
            "y": 0.0,
            "z": 0.0
        },
        {
            "number": 0,
            "type": "String",
            "code": "String",
            "label": "String",
            "x": 0.0,
            "y": 0.0,
            "z": 0.0
        }
    ],
    "connections": [
        {
            "node1": 0,
            "node2": 0,
            "distance": 0.0
        },
        {
            "node1": 0,
            "node2": 0,
            "distance": 0.0
        }
    ]
}
```
**HTTP-statuses:** 500, 400, 200




****
    
### POST `/api/admin/locationnodenetwork/{Addressid}`
Post a node into the server. You can only do this when it does not exist already on the server otherwhise you will get an error. You also have to specify an address that corresponds with the locationNodeNetwork that you are about to add. It will then automatically add a new building to the database with in it the locatonName of the locationNodeNetwork and the address_id of the address that you specified.

Put the address_id of the address that corresponds with the locationNodeNetwork in the URL.

**Requested pathvariable:**
```properties
addressid=[string]
```

**Upload file with the following layout:**

``` json
{
    "locationName": "String",
    "nodes": [
        {
            "number": 0,
            "type": "String",
            "code": "String",
            "label": "String",
            "x": 0.0,
            "y": 0.0,
            "z": 0.0
        },
        {
            "number": 0,
            "type": "String",
            "code": "String",
            "label": "String",
            "x": 0.0,
            "y": 0.0,
            "z": 0.0
        }
    ],
    "connections": [
        {
            "node1": 0,
            "node2": 0,
            "distance": 0.0
        },
        {
            "node1": 0,
            "node2": 0,
            "distance": 0.0
        }
    ]
}
```
    
**Response:**

``` json
{
    "locationName": "String",
    "nodes": [
        {
            "number": 0,
            "type": "String",
            "code": "String",
            "label": "String",
            "x": 0.0,
            "y": 0.0,
            "z": 0.0
        },
        {
            "number": 0,
            "type": "String",
            "code": "String",
            "label": "String",
            "x": 0.0,
            "y": 0.0,
            "z": 0.0
        }
    ],
    "connections": [
        {
            "node1": 0,
            "node2": 0,
            "distance": 0.0
        },
        {
            "node1": 0,
            "node2": 0,
            "distance": 0.0
        }
    ]
}
```

**HTTP-statuses:** 500, 400, 401, 201




****

### DELETE `/api/admin/locationnodenetwork/{locationname}`
Deletes the locationNodeNetwork indicated by the locationName in the URL. This also deletes the buildingobject in the database.

**Requested pathvariable:**
```properties
locationname=[string]
```
    
**HTTP-statuses:** 500, 400, 401, 204




****
    
### PUT `/api/admin/locationnodenetwork`
Update a certain locationNodeNetwork. It deletes the old one and replaces it with this one. This also updates the buildingobject in the database.

**Requested parameters:**
```properties
addressId=[integer]
locationName=[string]
```

**Upload a file with the following layout:**

 ``` json
{
    "locationName": "String",
    "nodes": [
        {
            "number": 0,
            "type": "String",
            "code": "String",
            "label": "String",
            "x": 0.0,
            "y": 0.0,
            "z": 0.0
        },
        {
            "number": 0,
            "type": "String",
            "code": "String",
            "label": "String",
            "x": 0.0,
            "y": 0.0,
            "z": 0.0
        }
    ],
    "connections": [
        {
            "node1": 0,
            "node2": 0,
            "distance": 0.0
        },
        {
            "node1": 0,
            "node2": 0,
            "distance": 0.0
        }
    ]
}
```
    
**Response:**

``` json
{
    "locationName": "String",
    "nodes": [
        {
            "number": 0,
            "type": "String",
            "code": "String",
            "label": "String",
            "x": 0.0,
            "y": 0.0,
            "z": 0.0
        },
        {
            "number": 0,
            "type": "String",
            "code": "String",
            "label": "String",
            "x": 0.0,
            "y": 0.0,
            "z": 0.0
        }
    ],
    "connections": [
        {
            "node1": 0,
            "node2": 0,
            "distance": 0.0
        },
        {
            "node1": 0,
            "node2": 0,
            "distance": 0.0
        }
    ]
}
```
    
**HTTP-statuses:** 500, 400, 401, 201




****
### GET `/api/locationnodenetwork`
Get nodes by type in a locationNodeNetwork

**Requested parameters:**
```properties
locationName=[string]
type=[string]
```

**Response:**

``` json
[
    {
        "number": 0,
        "type": "String",
        "code": "String",
        "label": "String",
        "x": 0.0,
        "y": 0.0,
        "z": 0.0
    },
    {
        "number": 0,
        "type": "String",
        "code": "String",
        "label": "String",
        "x": 0.0,
        "y": 0.0,
        "z": 0.0
    }
]
```

**HTTP-statuses:** 500, 400, 200



****
### GET `/api/locationnodenetwork/room`
Get all nodes that are a room

**Response:**
``` json
[
    {
        "locationName": "string",
        "nodes": [
            {
                "code": "string",
                "label": "string",
                "number": 0,
                "type": "string",
                "x": 0.0,
                "y": 0.0,
                "z": 0.0
            }
        ]
    },
    {
        "locationName": "string",
        "nodes": [
            {
                "code": "string",
                "label": "string",
                "number": 0,
                "type": "string",
                "x": 0.0,
                "y": 0.0,
                "z": 0.0
            }
        ]
    }
]
```
**HTTP-statuses:** 500, 400, 200

***

### GET `/api/routes`
Get the route between two nodes.

**Requested parameters:**
```properties
from=[integer]
to=[integer]
locationName=[string]
```

**Response:**
``` json
[
    {
        "number": 0,
        "type": "String",
        "code": "String",
        "label": "String",
        "x": 0.0,
        "y": 0.0,
        "z": 0.0
    },
    {
        "number": 0,
        "type": "String",
        "code": "String",
        "label": "String",
        "x": 0.0,
        "y": 0.0,
        "z": 0.0
    }
]
```
**HTTP-statuses:** 500, 400, 200
