# Wildorado API Documentation

## User Authentication & Authorization

### All Endpoints that Require Authentication
All endpoints that require a current user to be logged in.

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
All endpoints that require authentication and the current user does not have the correct role(s) or permission(s).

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

## User Profiles

### Get Current User
Returns the currently logged-in user’s information.

- **Require Authentication:** ✅ Yes
- **Method:** GET
- **Route:** `/api/users/me`
- **Body:** None

**Success Response:**

- **Status Code:** 200 OK
- **Body:**
  ```json
  {
    "user": {
      "id": 1,
      "username": "john_doe",
      "email": "john.doe@example.com",
      "interests": ["hiking", "rafting"]
    }
  }
  ```

### Register a New User
Creates a new user account.

- **Require Authentication:** ❌ No
- **Method:** POST
- **Route:** `/api/auth/signup`
- **Headers:**
  - Content-Type: application/json
- **Body:**
  ```json
  {
    "username": "john_doe",
    "email": "john.doe@example.com",
    "password": "securepassword"
  }
  ```

**Success Response:**

- **Status Code:** 201 Created
- **Body:**
  ```json
  {
    "user": {
      "id": 1,
      "username": "john_doe",
      "email": "john.doe@example.com"
    }
  }
  ```

**Error Response: User Already Exists**

- **Status Code:** 400 Bad Request
- **Body:**
  ```json
  {
    "errors": {
      "email": "Email is already in use."
    }
  }
  ```

### Update User Profile
Edit user profile details.

- **Require Authentication:** ✅ Yes
- **Method:** PUT
- **Route:** `/api/users/me`
- **Headers:**
  - Content-Type: application/json
- **Body:**
  ```json
  {
    "username": "new_username",
    "interests": ["climbing", "camping"]
  }
  ```

**Success Response:**

- **Status Code:** 200 OK
- **Body:**
  ```json
  {
    "user": {
      "id": 1,
      "username": "new_username",
      "interests": ["climbing", "camping"]
    }
  }
  ```

### Delete User Profile
Deletes the user’s own account.

- **Require Authentication:** ✅ Yes
- **Method:** DELETE
- **Route:** `/api/users/me`
- **Body:** None

**Success Response:**

- **Status Code:** 200 OK
- **Body:**
  ```json
  {
    "message": "User account deleted successfully."
  }
  ```

## Activities (Admin Only)

### Get All Activities
Returns a list of all available activities.

- **Require Authentication:** ❌ No
- **Method:** GET
- **Route:** `/api/activities`
- **Body:** None

**Success Response:**

- **Status Code:** 200 OK
- **Body:**
  ```json
  {
    "activities": [
      {"id": 1, "name": "Hiking"},
      {"id": 2, "name": "Kayaking"}
    ]
  }
  ```

### Create a New Activity (Admin Only)

- **Require Authentication:** ✅ Yes (Admin)
- **Method:** POST
- **Route:** `/api/activities`
- **Headers:**
  - Content-Type: application/json
- **Body:**
  ```json
  {
    "name": "Rock Climbing"
  }
  ```

**Success Response:**

- **Status Code:** 201 Created
- **Body:**
  ```json
  {
    "activity": {"id": 3, "name": "Rock Climbing"}
  }
  ```

### Delete an Activity (Admin Only)

- **Require Authentication:** ✅ Yes (Admin)
- **Method:** DELETE
- **Route:** `/api/activities/:id`
- **Body:** None

**Success Response:**

- **Status Code:** 200 OK
- **Body:**
  ```json
  {
    "message": "Activity deleted successfully."
  }
  ```

## Events

### Get All Events
Returns a list of all events.

- **Require Authentication:** ❌ No
- **Method:** GET
- **Route:** `/api/events`
- **Body:** None

**Success Response:**

- **Status Code:** 200 OK
- **Body:**
  ```json
  {
    "events": [
      {"id": 1, "title": "Mountain Hike", "location": "Rocky Mountains", "date": "2025-06-10"}
    ]
  }
  ```

### Create a New Event

- **Require Authentication:** ✅ Yes
- **Method:** POST
- **Route:** `/api/events`
- **Headers:**
  - Content-Type: application/json
- **Body:**
  ```json
  {
    "title": "Sunset Kayaking",
    "location": "Lake Tahoe",
    "date": "2025-07-15"
  }
  ```

**Success Response:**

- **Status Code:** 201 Created
- **Body:**
  ```json
  {
    "event": {"id": 2, "title": "Sunset Kayaking", "location": "Lake Tahoe", "date": "2025-07-15"}
  }
  ```

---

This documentation provides an overview of the API endpoints, authentication requirements, and expected responses for the Wildorado project. More routes can be added as the project expands.

