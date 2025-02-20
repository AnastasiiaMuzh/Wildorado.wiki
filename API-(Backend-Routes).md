# Wildorado API Documentation

## User Authentication & Authorization

### All endpoints that require authentication
All endpoints that require a current user to be logged in.

#### Request
- Endpoints that require authentication

#### Error Response: Require authentication
- **Status Code:** `401 Unauthorized`
- **Headers:**
  - `Content-Type: application/json`

#### Body:
```json
{
    "errors": {
        "message": "Authentication required"
    }
}
```

### All endpoints that require proper authorization
All endpoints that require authentication and the current user does not have the correct role(s) or permission(s).

#### Request
- Endpoints that require proper authorization

#### Error Response: Require proper authorization
- **Status Code:** `401 Unauthorized`
- **Headers:**
  - `Content-Type: application/json`

#### Body:
```json
{
    "errors": {
        "message": "Unauthorized"
    }
}
```

---

## User Routes

### Get the Current User
Returns the information about the current user that is logged in.

- **Require Authentication:** `true`
- **Method:** `GET`
- **Route:** `/api/users/:userId`
- **Body:** `none`

#### Success Response (Logged-in User)
- **Status Code:** `200 OK`
- **Headers:** `Content-Type: application/json`

#### Body:
```json
{
    "user": {
        "id": 1,
        "username": "JohnDoe",
        "email": "john.doe@example.com"
    }
}
```

#### Success Response (No User Logged In)
- **Status Code:** `200 OK`
- **Headers:** `Content-Type: application/json`

#### Body:
```json
{
    "user": null
}
```

### Register a New User
Creates a new user account.

- **Require Authentication:** `false`
- **Method:** `POST`
- **Route:** `/api/auth/signup`
- **Headers:** `Content-Type: application/json`

#### Body:
```json
{
    "username": "JohnDoe",
    "email": "john.doe@example.com",
    "password": "securepassword"
}
```

#### Success Response
- **Status Code:** `201 Created`
- **Headers:** `Content-Type: application/json`

#### Body:
```json
{
    "user": {
        "id": 1,
        "username": "JohnDoe",
        "email": "john.doe@example.com"
    }
}
```

#### Error Response: User Already Exists
- **Status Code:** `400 Bad Request`
- **Headers:** `Content-Type: application/json`

#### Body:
```json
{
    "errors": {
        "email": "Email is already in use."
    }
}
```

---

## Activities Routes

### View All Activities
Returns a list of available activity categories.

- **Require Authentication:** `false`
- **Method:** `GET`
- **Route:** `/api/activities`
- **Body:** `none`

#### Success Response
- **Status Code:** `200 OK`
- **Headers:** `Content-Type: application/json`

#### Body:
```json
{
    "activities": [
        { "id": 1, "name": "Hiking" },
        { "id": 2, "name": "Rafting" }
    ]
}
```

---

## Locations Routes

### View All Locations
Returns a list of locations for each activity.

- **Require Authentication:** `false`
- **Method:** `GET`
- **Route:** `/api/locations`
- **Body:** `none`

#### Success Response
- **Status Code:** `200 OK`
- **Headers:** `Content-Type: application/json`

#### Body:
```json
{
    "locations": [
        { "id": 1, "name": "Rocky Mountains", "activity": "Hiking" },
        { "id": 2, "name": "Colorado River", "activity": "Rafting" }
    ]
}
```

---

## Events Routes

### View All Events
Returns a list of all created events.

- **Require Authentication:** `false`
- **Method:** `GET`
- **Route:** `/api/events`
- **Body:** `none`

#### Success Response
- **Status Code:** `200 OK`
- **Headers:** `Content-Type: application/json`

#### Body:
```json
{
    "events": [
        { "id": 1, "name": "Mountain Hiking Trip", "location": "Rocky Mountains" },
        { "id": 2, "name": "Whitewater Rafting", "location": "Colorado River" }
    ]
}
```

---

## Comments Routes

### View All Comments on an Event
Returns all comments on a specific event.

- **Require Authentication:** `false`
- **Method:** `GET`
- **Route:** `/api/events/:eventId/comments`
- **Body:** `none`

#### Success Response
- **Status Code:** `200 OK`
- **Headers:** `Content-Type: application/json`

#### Body:
```json
{
    "comments": [
        { "id": 1, "user": "JohnDoe", "comment": "Excited for this event!" }
    ]
}
```

---

## Favorites Routes (Optional)

### View Favorites
Returns a list of the user's saved locations or events.

- **Require Authentication:** `true`
- **Method:** `GET`
- **Route:** `/api/favorites`
- **Body:** `none`

#### Success Response
- **Status Code:** `200 OK`
- **Headers:** `Content-Type: application/json`

#### Body:
```json
{
    "favorites": [
        { "id": 1, "type": "Location", "name": "Rocky Mountains" }
    ]
}
```

---

This documentation provides an overview of the API endpoints, authentication requirements, and expected responses for the Wildorado project. More routes can be added as the project expands.

