# Wildorado API Documentation

## User Authentication & Authorization

### All Endpoints that Require Authentication

All endpoints that require a current user to be logged in.

**Request:** Any endpoints that require authentication.

**Error Response: Require Authentication**

- **Status Code:** 401 Unauthorized
- **Headers:**
  - Content-Type: application/json
- **Body:**
  ```json
  {
    "errors": {
      "message": "Authentication required"
    }
  }
  ```

### All Endpoints that Require Proper Authorization

All endpoints that require authentication AND that the current role or is the permission(s).
**Request:** Endpoints that require proper authorization.

**Error Response: Require Proper Authorization**

- **Status Code:** 403 Forbidden
- **Headers:**
  - Content-Type: application/json
- **Body:**
  ```json
  {
    "errors": {
      "message": "Unauthorized"
    }
  }
  ```

## User Authentication

### Get the Current User

Returns the information about the current user that is logged in.

- **Require Authentication:** ❌ No
- **Method:** GET
- **Route:** `/api/users/:userId`
- **Body:** None

**Success Response when there is a logged-in user**

- **Status Code:** 200
- **Headers:
- **Content-Type: application/json
- **Body:**
  ```json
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

**Success Response when there is no logged-in user**

- **Status Code:** 200 OK
- **Body:**
  ```json
  {
    "user": null
  }
  ```

### Log In a User

Logs in a user with valid credentials and returns the current user's information.

- **Require Authentication:** ❌ No
- **Method:** POST
- **Route:** `/api/auth/login`
- **Headers:** Content-Type: application/json
- **Body:**
  ```json
  {
    "email": "demo@aa.io",
    "password": "password"
  }
  ```

**Success Response**

- **Status Code:** 200 OK
- **Body:**
  ```json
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

**Error Response: Invalid credentials**

- **Status Code:** 401 Unauthorized
- **Body:**
  ```json
  {
    "email": [
      "Email provided not found."
    ],
    "password": [
      "No such user exists.",
      "Password was incorrect."
    ]
  }
  ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current user's information.

- **Require Authentication:** ❌ No
- **Method:** POST
- **Route:** `/api/auth/signup`
- **Headers:** Content-Type: application/json
- **Body:**
  ```json
  {
    "firstName": "John",
    "lastName": "Smith",
    "email": "john.smith@gmail.com",
    "username": "JohnSmith",
    "password": "secret password"
  }
  ```

**Success Response**

- **Status Code:** 201 Created
- **Body:**
  ```json
  {
    "user": {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith"
    }
  }
  ```

**Error response: User already exists**

- **Status Code:** 401 Unauthorized
- **Body:**
  ```json
  {
    "email": [
      "Email address is already in use."
    ],
    "username": [
      "Username is already in use."
    ]
  }
  ```

## Activities (Admin Only)

### Get All Activities

Returns a list of all available activities.

- **Require Authentication:** ❌ No
- **Method:** GET
- **Route:** `/api/activities`
- **Body:** None

**Success Response**

- **Status Code:** 200 OK
- **Body:**
  ```json
  {
    "Activities": [
      {
        "id": 1,
        "name": "Hiking",
        "description": "Long scenic walking"
      },
      {
        "id": 2,
        "name": "Kayaking",
        "description": "River or lake adventures"
      }
    ]
  }
  ```

### Create an Activity (Admin Only)

Creates and returns a new activity.

- **Require Authentication:** ✅ Yes (Admin)
- **Method:** POST
- **Route:** `/api/activities`
- **Headers:** Content-Type: application/json
- **Body:**
  ```json
  {
    "name": "Climbing",
    "description": "Rock or ice climbing"
  }
  ```

**Success Response**

- **Status Code:** 201 Created
- **Body:**
  ```json
  {
    "id": 3,
    "name": "Climbing",
    "description": "Rock or ice climbing"
  }
  ```

**Error Response: Body validation errors**

- **Status Code:** 400 Bad Request
- **Body:**
  ```json
  {
    "message": "Validation error",
    "errors": {
      "name": "Name is required"
    }
  }
  ```


