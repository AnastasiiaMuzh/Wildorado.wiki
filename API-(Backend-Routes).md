# Wildorado API Documentation


## **USER AUTHENTICATION/AUTHORIZATION**

### **All endpoints that require authentication**

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
    * Status Code: 401
    * Headers:
        * Content-Type: application/json

Body: 
```
{
    "errors": {
        "message": "Authentication required"
    }
}
```

### **All endpoints that require proper authorization**

All endpoints that require authentication and the current user does not have the correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
    * Status Code: 401
    * Headers:
        * Content-Type: application/json

Body: 
```
{
    "errors": {
        "message": "Unauthorized"
    }
}
```

### **Get the Current User**

Returns the information about the current user that is logged in.

* Require Authentication: false
* Request
    * Method: GET
    * Route path: /api/users/:userId
    * Body: none
* Successful Response when there is a logged in user
    * Status Code: 200
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "user": {
    "id": 1,
    "firstName": "John",
    "lastName": "Smith", 
    "username": "Smith_John",
    "email": "john.smith@gmail.com"
  }
}
```

* Successful Response when there is no logged-in user
    * Status Code: 200
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "user": null
}
```

### **Log In a User**

Logs in a current user with valid credentials and returns the current user's information.

* Require Authentication: false
* Request
    * Method: POST
    * Route path: /api/auth/login
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "email": "demo@aa.io",
  "password": "password"
}
```

* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "user": {
    "id": 1,
    "firstName": "John",
    "lastName": "Smith", 
    "username": "Smith_John",
    "email": "john.smith@gmail.com"
  }
}
```

* Error Response: Invalid credentials
    * Status Code: 401
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "email": [
    "Email provided not found."
  ]
}
```

### **Delete User Profile**

Deletes the currently authenticated user's profile. This action is irreversible.

* Require Authentication: true
* Request
    * Method: DELETE
    * Route path: /api/users/me
    * Headers:
        * Authorization: Bearer <token>

Body: `None`

* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "message": "User profile successfully deleted."
}
```

* Error Response: Unauthorized
    * Status Code: 401
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "errors": {
    "message": "Unauthorized. Please log in."
  }
}
```

* Error Response: User Not Found
    * Status Code: 404
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "errors": {
    "message": "User not found."
  }
}
```

