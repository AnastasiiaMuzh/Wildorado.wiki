# Wildorado API Documentation

## **USER AUTHENTICATION/AUTHORIZATION**

### **All endpoints that require authentication**
**All Endpoints that Require Authentication
**All endpoints that require a current user to be logged in.
```js

Request: Any endpoints that require authentication.

Error Response: Require Authentication

Status Code: 401 Unauthorized

Headers:

Content-Type: application/json

Body:

json
Copy
{
  "message": "Authentication required"
}
All Endpoints that Require Proper Authorization
All endpoints that require authentication AND that the current user has the proper permissions.

Request: Endpoints that require proper authorization.

Error Response: Require Proper Authorization

Status Code: 403 Forbidden

Headers:

Content-Type: application/json

Body:

json
Copy
{
  "message": "Unauthorized"
}
User Authentication
1. Get the Current User
Returns the information of the currently logged-in user.

Require Authentication: ✅ Yes

Method: GET

Route: /api/users/me

Headers:

Authorization: Bearer <token>

Body: None

Success Response
Status Code: 200 OK

Body:

json
Copy
{
  "id": 1,
  "username": "Demo",
  "email": "demo@aa.io",
  "avatar": "https://example.com/avatar.jpg",
  "bio": "I love hiking!",
  "interests": "Hiking, Camping"
}
Error: User Not Logged In
Status Code: 401 Unauthorized

Body:

json
Copy
{
  "message": "Authentication required"
}
2. Log In a User
Logs in a user and returns their information.

Require Authentication: ❌ No

Method: POST

Route: /api/auth/login

Headers:

Content-Type: application/json

Body:

json
Copy
{
  "email": "demo@aa.io",
  "password": "password"
}
Success Response
Status Code: 200 OK

Body:

json
Copy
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
Error: Invalid Credentials
Status Code: 401 Unauthorized

Body:

json
Copy
{
  "message": "Invalid email or password."
}
Error: User Not Found
Status Code: 404 Not Found

Body:

json
Copy
{
  "message": "User not found."
}
3. Sign Up a New User
Registers a new user and logs them in.

Require Authentication: ❌ No

Method: POST

Route: /api/auth/signup

Headers:

Content-Type: application/json

Body:

json
Copy
{
  "username": "new_user",
  "email": "newuser@aa.io",
  "password": "securepassword"
}
Success Response
Status Code: 201 Created

Body:

json
Copy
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
Error: User Already Exists
Status Code: 400 Bad Request

Body:

json
Copy
{
  "message": "Email or username is already in use."
}
Error: Invalid Data
Status Code: 400 Bad Request

Body:

json
Copy
{
  "message": "Password must be at least 6 characters long."
}
4. Get User Profile
Returns detailed profile information of a specific user.

Require Authentication: ❌ No

Method: GET

Route: /api/users/:userId

Body: None

Success Response
Status Code: 200 OK

Body:

json
Copy
{
  "id": 1,
  "username": "Demo",
  "email": "demo@aa.io",
  "avatar": "https://example.com/avatar.jpg",
  "bio": "I love hiking!",
  "interests": "Hiking, Camping"
}
Error: User Not Found
Status Code: 404 Not Found

Body:

json
Copy
{
  "message": "User not found."
}
5. Update User Profile
Allows users to update their profile information.

Require Authentication: ✅ Yes

Method: PUT

Route: /api/users/me

Headers:

Authorization: Bearer <token>

Content-Type: application/json

Body:

json
Copy
{
  "avatar": "new_avatar_url",
  "bio": "Updated bio here.",
  "interests": "New interests"
}
Success Response
Status Code: 200 OK

Body:

json
Copy
{
  "id": 1,
  "username": "Demo",
  "email": "demo@aa.io",
  "avatar": "new_avatar_url",
  "bio": "Updated bio here.",
  "interests": "New interests"
}
Error: Unauthorized
Status Code: 401 Unauthorized

Body:

json
Copy
{
  "message": "Unauthorized. Please log in."
}
Error: Invalid Data
Status Code: 400 Bad Request

Body:

json
Copy
{
  "message": "Bio cannot be longer than 500 characters."
}
6. Get Friends List
Retrieves a list of a user's friends.

Require Authentication: ✅ Yes

Method: GET

Route: /api/users/me/friends

Headers:

Authorization: Bearer <token>

Body: None

Success Response
Status Code: 200 OK

Body:

json
Copy
{
  "friends": [
    { "id": 2, "username": "Marnie" },
    { "id": 3, "username": "Bobbie" }
  ]
}
Error: Unauthorized
Status Code: 401 Unauthorized

Body:

json
Copy
{
  "message": "Unauthorized. Please log in."
}
7. Send Friend Request
Sends a friend request to another user.

Require Authentication: ✅ Yes

Method: POST

Route: /api/users/:userId/friends

Headers:

Authorization: Bearer <token>

Body: None

Success Response
Status Code: 201 Created

Body:

json
Copy
{
  "message": "Friend request sent successfully."
}
Error: Already Friends
Status Code: 400 Bad Request

Body:

json
Copy
{
  "message": "You are already friends."
}
Error: Cannot Add Yourself
Status Code: 400 Bad Request

Body:

json
Copy
{
  "message": "You cannot send a friend request to yourself."
}
8. Delete User Account
Deletes the currently authenticated user's account. This action is irreversible.

Require Authentication: ✅ Yes

Method: DELETE

Route: /api/users/me

Headers:

Authorization: Bearer <token>

Body: None

Success Response
Status Code: 200 OK

Body:

json
Copy
{
  "message": "User account successfully deleted."
}
Error: Unauthorized
Status Code: 401 Unauthorized

Body:

json
Copy
{
  "message": "Unauthorized. Please log in."
}
Error: User Not Found
Status Code: 404 Not Found

Body:

json
Copy
{
  "message": "User not found."
}
