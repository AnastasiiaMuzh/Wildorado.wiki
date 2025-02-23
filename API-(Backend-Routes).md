## **USER AUTHENTICATION/AUTHORIZATION**

### **All Endpoints that Require Authentication**

All endpoints that require a current user to be logged in.

* Request: Any endpoints that require authentication.
* Error Response: Require Authentication
    * Status Code: 401 Unauthorized
    * Headers:
        * Content-Type: application/json

* Body: 
```
{
  "message": "Authentication required"
}
```

### **All Endpoints that Require Proper Authorization**

All endpoints that require authentication AND that the current user has the proper permissions.

* Request: Endpoints that require proper authorization.
* Error Response: Require Proper Authorization
    * Status Code: 403 Forbidden
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "message": "Unauthorized"
}
```

### **Get the Current User**

Returns the information of the currently logged-in user.

* Require Authentication: ✅ Yes
* Method: GET
* Route: /api/users/me

**Headers:**
```
Authorization: Bearer <token>
```

* Success Response
    * Status Code: 200 OK

Body: 
```
{
  "id": 1,
  "username": "Demo",
  "email": "demo@aa.io",
  "avatar": "https://example.com/avatar.jpg",
  "bio": "I love hiking!",
  "interests": "Hiking, Camping"
}
```

* Error: User Not Logged In
    * Status Code: 401 Unauthorized

Body: 
```
{
  "message": "Authentication required"
}
```

### **Log In a User**

Logs in a user and returns their information.

* Require Authentication: ❌ No
* Method: POST
* Route: /api/auth/login

**Headers:**
```
Content-Type: application/json
```

Body: 
```
{
  "email": "demo@aa.io",
  "password": "password"
}
```

* Success Response
    * Status Code: 200 OK

Body: 
```
{
  "user": {
    "id": 1,
    "username": "Demo",
    "email": "demo@aa.io",
    "avatar": "https://example.com/avatar.jpg",
    "bio": "I love hiking!",
    "interests": "Hiking, Camping"
  }
}
```

* Error: Invalid Credentials
    * Status Code: 401 Unauthorized

Body: 
```
{
  "message": "Invalid email or password."
}
```

* Error: User Not Found
    * Status Code: 404 Not Found

Body: 
```
{
  "message": "User not found."
}
```

### **Sign Up a New User**

Registers a new user and logs them in.

* Require Authentication: ❌ No
* Method: POST
* Route: /api/auth/signup

**Headers:**
```
Content-Type: application/json
```

Body: 
```
{
  "username": "new_user",
  "email": "newuser@aa.io",
  "password": "securepassword"
}
```

* Success Response
    * Status Code: 201 Created

Body: 
```
{
  "user": {
    "id": 2,
    "username": "new_user",
    "email": "newuser@aa.io",
    "avatar": null,
    "bio": null,
    "interests": null
  }
}
```

* Error: User Already Exists
    * Status Code: 400 Bad Request

Body: 
```
{
  "message": "Email or username is already in use."
}
```

* Error: Invalid Data
    * Status Code: 400 Bad Request

Body: 
```
{
  "message": "Password must be at least 6 characters long."
}
```

## **Get User Profile**

Returns detailed profile information of a specific user.

* Require Authentication: ❌ No
* Method: GET
* Route: /api/users/:userId

* Body: None

* Success Response
    * Status Code: 200 OK

*Body:
```
{
  "id": 1,
  "username": "Demo",
  "email": "demo@aa.io",
  "avatar": "https://example.com/avatar.jpg",
  "bio": "I love hiking!",
  "interests": "Hiking, Camping"
}
```
* Error: User Not Found
    * Status Code: 404 Not Found

* Body:
```
{
  "message": "User not found."
}
```

## **Get User Profile**

Returns detailed profile information of a specific user.

* Require Authentication: ❌ No
* Method: GET
* Route: /api/users/:userId
* Body: None

* Success Response
    * Status Code: 200 OK

* Body:
```
{
  "id": 1,
  "username": "Demo",
  "email": "demo@aa.io",
  "avatar": "https://example.com/avatar.jpg",
  "bio": "I love hiking!",
  "interests": "Hiking, Camping"
}
```
* Error: User Not Found
    * Status Code: 404 Not Found

*Body:
```
{
  "message": "User not found."
}
```

### **Update User Profile**

Allows users to update their profile information.

* Require Authentication: ✅ Yes
* Method: PUT
* Route: /api/users/userId

**Headers:**
```
Authorization: Bearer <token>
Content-Type: application/json
```

Body: 
```
{
  "avatar": "new_avatar_url",
  "bio": "Updated bio here.",
  "interests": "New interests"
}
```

* Success Response
    * Status Code: 200 OK

* Body: 
```
{
  "id": 1,
  "username": "Demo",
  "email": "demo@aa.io",
  "avatar": "new_avatar_url",
  "bio": "Updated bio here.",
  "interests": "New interests"
}
```

* Error: Unauthorized
    * Status Code: 401 Unauthorized

*  Body: 
```
{
  "message": "Unauthorized. Please log in."
}
```

* Error: Invalid Data
    * Status Code: 400 Bad Request

* Body: 
```
{
  "message": "Bio cannot be longer than 500 characters."
}
```

## **Get Friends List**

Retrieves a list of a user's friends.

* Require Authentication: ✅ Yes
* Method: GET
* Route: /api/users/me/friends
** Headers: **
```
Authorization: Bearer <token>
```
* Body: None
    * Success Response
    * Status Code: 200 OK
    * Body:
```
{
  "friends": [
    { "id": 2, "username": "Marnie" },
    { "id": 3, "username": "Bobbie" }
  ]
}
```
* Error: Unauthorized
    * Status Code: 401 Unauthorized

* Body:
```
{
  "message": "Unauthorized. Please log in."
}
```

## **Send Friend Request**

Sends a friend request to another user.

* Require Authentication: ✅ Yes
* Method: POST
* Route: /api/users/:userId/friends
* Headers:
* Authorization: Bearer <token>
* Body: None
    * Success Response
    * Status Code: 201 Created

* Body:
```
{
  "message": "Friend request sent successfully."
}
```
* Error: Already Friends
    * Status Code: 400 Bad Request

* Body:
```
{
  "message": "You are already friends."
}
```
* Error: Cannot Add Yourself
    * Status Code: 400 Bad Request

*Body:
```
{
  "message": "You cannot send a friend request to yourself."
}
```

### **Delete User Profile**

Deletes the currently authenticated user's profile. This action is irreversible.

* Require Authentication: ✅ Yes
* Method: DELETE
* Route: /api/users/me

**Headers:**
```
Authorization: Bearer <token>
```

* Success Response
    * Status Code: 200 OK

Body: 
```
{
  "message": "User profile successfully deleted."
}
```

* Error: Unauthorized
    * Status Code: 401 Unauthorized

Body: 
```
{
  "message": "Unauthorized. Please log in."
}
```

* Error: User Not Found
    * Status Code: 404 Not Found

Body: 
```
{
  "message": "User not found."
}
```
## Categories

### **Get all Categories**

Returns all the categories.

* Require Authentication: ❌ No
* Method: GET
* Route: /api/categories

* Body: None

    * Success Response
    * Status Code: 200 OK

**Headers:**
```
Content-Type: application/json
```
* Body:
```
{
  "Categories": [
    {
      "id": 1,
      "name": "Hiking"
    },
    {
      "id": 2,
      "name": "Rock Climbing"
    }
  ]
}
```
* Error: Server Error
* Status Code: 500 Internal Server Error

* Body:
```
{
  "message": "Server Error",
  "errors": "Error message details"
}
```
* Error: No Categories Found
* Status Code: 404 Not Found

* Body:
```
{
  "message": "No categories found."
}
```

## **Locations**

### **Get All Locations**

Returns all locations without filters.

* Require Authentication: ❌ No
* Method: GET
* Route: /api/locations

* Body: None

    * Success Response
    * Status Code: 200 OK

**Headers:**
```
Content-Type: application/json
```
* Body:
```
{
  "Locations": [
    {
      "id": 1,
      "name": "Mount Elbrus",
      "city": "Elbrus Region",
      "height": 5642,
      "previewImage": "image url",  // or null
      "avgRating": 4.5,
      "reviewsCount": 25
    }
  ]
}
```
* Error: No Locations Found
* Status Code: 404 Not Found

* Body:
```
{
  "message": "No locations found."
}
```
### **Get All Locations with Filters**

Returns all locations with optional filters.

* Require Authentication: ❌ No
* Method: GET
* Route: /api/locations/filtered

* Body: None

    * Success Response
    * Status Code: 200 OK

**Headers:**
```
Content-Type: application/json
```
* Body:
```
{
  "Locations": [
    {
      "id": 1,
      "name": "Mount Elbrus",
      "city": "Elbrus Region",
      "height": 5642,
      "previewImage": "image url",  // or null
      "avgRating": 4.5,
      "reviewsCount": 25
    }
  ]
}
```
* Error: Query Parameter Validation Errors
* Status Code: 400 Bad Request

* Body:
```
{
  "message": "Bad Request",
  "errors": {
    "minHeight": "Minimum height must be greater than or equal to 0",
    "maxHeight": "Maximum height must be greater than or equal to 0",
    "difficulty": "Difficulty must be Easy, Medium, or Hard",
    "river_class": "River class must be I, II, III, IV, or V"
  }
}
```
* Error: No Locations Found
* Status Code: 404 Not Found

* Body:
```
{
  "message": "No locations found."
}
```

### **Get Locations Owned by Current User**

Returns all locations created by the currently logged-in user.

* Require Authentication: ✅ Yes
* Method: GET
* Route: /api/locations/owned

**Headers:**
```
Authorization: Bearer <token>
```
* Body: None

    * Success Response
    * Status Code: 200 OK

**Headers:**
```
Content-Type: application/json
```
* Body:
```
{
  "Locations": [
    {
      "id": 1,
      "name": "Mount Elbrus",
      "city": "Elbrus Region",
      "height": 5642,
      "previewImage": "image url",  // or null
      "avgRating": 4.5,
      "reviewsCount": 25
    }
  ]
}
```
* Error: Unauthorized
* Status Code: 401 Unauthorized

* Body:
```
{
  "message": "Authentication required"
}
```
* Error: No Locations Found
* Status Code: 404 Not Found

* Body:
```
{
  "message": "No locations found."
}
```

### **Get Location Details**

* Returns the details of a location specified by its ID.
* Require Authentication: ❌ No
* Method: GET
* Route: /api/locations/:id

* Body: None

    * Success Response
    * Status Code: 200 OK

**Headers:**
```
Content-Type: application/json
```
* Body:
```
{
  "id": 1,
  "name": "Mount Elbrus",
  "categoryId": 1,
  "ownerId": 1,
  "city": "Elbrus Region",
  "description": "The highest peak in Russia",
  "height": 5642,
  "difficulty": "Hard",
  "distance": 21.5,
  "river_class": null,
  "lake": false,
  "fireAllowed": false,
  "maxTents": 10,
  "routeType": "Circular",
  "bestSeason": "Summer",
  "avgRating": 4.5,
  "reviewsCount": 25,
  "LocationImages": [],  // or array of images
  "Reviews": []  // or array of reviews
}
```
* Error: Location Not Found
* Status Code: 404 Not Found

* Body:
```
{
  "message": "Location not found."
}
```
### **Create a Location**

Creates and returns a new location.

* Require Authentication: ✅ Yes
* Method: POST
* Route: /api/locations

**Headers:**
```
Content-Type: application/json
```
* Body:
```
{
  "name": "New Location",
  "categoryId": 1,
  "city": "City",
  "description": "Location description",
  "height": 1000,
  "difficulty": "Medium",
  "distance": 15.5,
  "river_class": null,
  "lake": false,
  "fireAllowed": true,
  "maxTents": 5,
  "routeType": "Linear",
  "bestSeason": "Summer"
}
```

* Success Response
    * Status Code: 201 Created

* Body:
```
{
  "id": 1,
  "name": "New Location",
  "categoryId": 1,
  "ownerId": 1,
  "city": "City",
  "description": "Location description",
  "height": 1000,
  "difficulty": "Medium",
  "distance": 15.5,
  "river_class": null,
  "lake": false,
  "fireAllowed": true,
  "maxTents": 5,
  "routeType": "Linear",
  "bestSeason": "Summer",
  "createdAt": "2024-02-22 20:39:36",
  "updatedAt": "2024-02-22 20:39:36"
}
```
* Error: Body Validation Errors
* Status Code: 400 Bad Request

* Body:
```
{
  "message": "Bad Request",
  "errors": {
    "name": "Name is required",
    "categoryId": "Category is required",
    "city": "City is required",
    "description": "Description is required",
    "height": "Height must be a positive number",
    "difficulty": "Difficulty must be Easy, Medium, or Hard",
    "distance": "Distance must be a positive number"
  }
}
```
* Error: Unauthorized
* Status Code: 401 Unauthorized

* Body:
```
{
  "message": "Authentication required"
}
```

### **Edit a Location**

Updates and returns an existing location.

* Require Authentication: ✅ Yes
* Require Proper Authorization: Location must belong to the current user
* Method: PUT
* Route: /api/locations/:id

**Headers:**
```
Content-Type: application/json
```
* Body:
```
{
  "name": "Updated Location",
  "categoryId": 1,
  "city": "New City",
  "description": "Updated description",
  "height": 1200,
  "difficulty": "Hard",
  "distance": 18.5,
  "river_class": "III",
  "lake": true,
  "fireAllowed": false,
  "maxTents": 8,
  "routeType": "Circular",
  "bestSeason": "Autumn"
}
```
    * Success Response
    * Status Code: 200 OK

* Body:
```
{
  "id": 1,
  "name": "Updated Location",
  "categoryId": 1,
  "ownerId": 1,
  "city": "New City",
  "description": "Updated description",
  "height": 1200,
  "difficulty": "Hard",
  "distance": 18.5,
  "river_class": "III",
  "lake": true,
  "fireAllowed": false,
  "maxTents": 8,
  "routeType": "Circular",
  "bestSeason": "Autumn",
  "updatedAt": "2024-02-22 20:39:36"
}
```
* Error: Body Validation Errors
* Status Code: 400 Bad Request

* Body:
```
{
  "message": "Bad Request",
  "errors": {
    "name": "Name is required",
    "categoryId": "Category is required",
    "city": "City is required",
    "description": "Description is required",
    "height": "Height must be a positive number",
    "difficulty": "Difficulty must be Easy, Medium, or Hard",
    "river_class": "River class must be I, II, III, IV, or V"
  }
}
```
* Error: Location Not Found
    * Status Code: 404 Not Found

* Body:
```
{
  "message": "Location not found."
}
```
### **Delete a Location**

Deletes an existing location.

* Require Authentication: ✅ Yes
* Require Proper Authorization: Location must belong to the current user
* Method: DELETE
* Route: /api/locations/:id

* Body: None

    * Success Response
    * Status Code: 200 OK

* Body:
```
{
  "message": "Location successfully deleted."
}
```
    * Error: Location Not Found
    * Status Code: 404 Not Found

* Body:
```
{
  "message": "Location not found."
}
```
    * Error: Unauthorized
    * Status Code: 401 Unauthorized

* Body:
```
{
  "message": "Authentication required"
}
```
    * Error: Forbidden
    * Status Code: 403 Forbidden

* Body:
```
{
  "message": "You do not have permission to perform this action."
}
```
### **Location Images**

** Add an Image to a Location **

Creates and returns a new image for a location specified by its ID.

* Require Authentication: ✅ Yes
* Require Proper Authorization: Location must belong to the current user
* Method: POST
* Route: /api/locations/:id/images

**Headers:**
```
Content-Type: application/json
```
* Body:
```
{
  "url": "image url",
  "preview": true  // or false
}
```
    * Success Response
    * Status Code: 201 Created

* Body:
```
{
  "id": 1,
  "locationId": 1,
  "url": "image url",
  "preview": true,
  "createdAt": "2024-02-22 20:39:36",
  "updatedAt": "2024-02-22 20:39:36"
}
```
    * Error: Maximum Number of Images Reached
    * Status Code: 403 Forbidden

* Body:
```
{
  "message": "Maximum number of images reached for this location (10)"
}
```
    * Error: Location Not Found
    * Status Code: 404 Not Found

* Body:
```
{
  "message": "Location not found."
}
```

### **Update an Image for a Location**

Updates an existing image for a location specified by its ID.

* Require Authentication: ✅ Yes
* Require Proper Authorization: Location must belong to the current user
* Method: PUT
* Route: /api/locations/:id/images/:imageId

**Headers:**
```
Content-Type: application/json
```
* Body:
```
{
  "url": "new image url",
  "preview": false  // or true
}
```
    * Success Response
    * Status Code: 200 OK

* Body:
```
{
  "id": 1,
  "locationId": 1,
  "url": "new image url",
  "preview": false,
  "updatedAt": "2024-02-22 20:39:36"
}
```
    * Error: Image Not Found
    * Status Code: 404 Not Found

* Body:
```
{
  "message": "Image not found."
}
```
    * Error: Unauthorized
    * Status Code: 401 Unauthorized

*Body:
```
{
  "message": "Authentication required"
}
```

### **Delete an Image from a Location**

Deletes an existing image for a location specified by its ID.

* Require Authentication: ✅ Yes
* Require Proper Authorization: Location must belong to the current user
* Method: DELETE
* Route: /api/locations/:id/images/:imageId

*Body: None

    * Success Response
    * Status Code: 200 OK

* Body:
```
{
  "message": "Image successfully deleted."
}
```
    * Error: Image Not Found
    * Status Code: 404 Not Found

* Body:
```
{
  "message": "Image not found."
}
```
    * Error: Unauthorized
    * Status Code: 401 Unauthorized

* Body:
```
{
  "message": "Authentication required"
}


