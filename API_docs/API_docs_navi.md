# API Documentation

## Swagger-UI

**Swagger-ui on link `[host]:[port]/swagger-ui/index.html` when server is running. This contains a more detailed and interactive API-Documentation**

**When running on your own pc in the IDE, that would be `localhost:8080/swagger-ui/index.html`**

## Authentication

**This api uses BASIC API AUTHENTICATION for all the POST, PUT and DELETE endpoints. There are two roles a user can have: `"ADMIN"` and `"USER"`. Only admins can create and change users. Passwords will be encrypted and cannot be read by anyone after encryption.**

**Error format:**
```json
{
  "timestamp": "string",
  "status": 0,
  "error": "string",
  "message": "string",
  "path": "string"
}
```

## Navigation:
1. [Address](API_address)
2. [Building](API_building)
3. [Institute](API_institute)
4. [BuildingInstitute](API_building-institute)
5. [LocationNodeNetwork](API_location-node-network)
6. [Route-engine](API_location-node-network#get-apiroutes)
8. [Users](API_users)
