🛡 User Authentication & Authorization
🔒 Authentication Required
All endpoints that require authentication.

❌ Error Response: Authentication Required
css
Copy
Edit
**Status Code**: 401 Unauthorized  
**Headers**: Content-Type: application/json  
**Body**:
{
  "errors": {
    "message": "Authentication required"
  }
}
👤 Users
🔍 Get Current User
Returns the currently logged-in user's information.

markdown
Copy
Edit
**Require Authentication**: true  
**Method**: GET  
**Route**: /api/users/:userId  
**Body**: none
✅ Success Response: Logged-in User

css
Copy
Edit
**Status Code**: 200 OK  
**Headers**: Content-Type: application/json  
**Body**:
{
  "user": {
    "id": 1,
    "username": "JohnDoe",
    "email": "john.doe@example.com"
  }
}
❌ Success Response: No User Logged In

css
Copy
Edit
**Status Code**: 200 OK  
**Body**:
{
  "user": null
}
📝 Register a New User
Creates a new user account.

makefile
Copy
Edit
**Require Authentication**: false  
**Method**: POST  
**Route**: /api/auth/signup  
**Headers**: Content-Type: application/json  
**Body**:
{
  "username": "JohnDoe",
  "email": "john.doe@example.com",
  "password": "securepassword"
}
✅ Success Response

css
Copy
Edit
**Status Code**: 201 Created  
**Body**:
{
  "user": {
    "id": 1,
    "username": "JohnDoe",
    "email": "john.doe@example.com"
  }
}
❌ Error Response: User Already Exists

css
Copy
Edit
**Status Code**: 400 Bad Request  
**Body**:
{
  "errors": {
    "email": "Email is already in use."
  }
}
🏕 Activities
🔍 View All Activities
Returns a list of available activity categories.

markdown
Copy
Edit
**Require Authentication**: false  
**Method**: GET  
**Route**: /api/activities  
**Body**: none
✅ Success Response

css
Copy
Edit
**Status Code**: 200 OK  
**Body**:
{
  "activities": [
    {
      "id": 1,
      "name": "Hiking",
      "description": "Explore nature trails and mountains"
    },
    {
      "id": 2,
      "name": "Kayaking",
      "description": "Paddle through rivers and lakes"
    }
  ]
}
➕ Create a New Activity (Admin Only)
Adds a new activity to the system.

pgsql
Copy
Edit
**Require Authentication**: true  
**Require Authorization**: Admin  
**Method**: POST  
**Route**: /api/activities  
**Body**:
{
  "name": "Rock Climbing",
  "description": "Climb natural rock formations"
}
✅ Success Response

css
Copy
Edit
**Status Code**: 201 Created  
**Body**:
{
  "id": 3,
  "name": "Rock Climbing",
  "description": "Climb natural rock formations"
}
🎉 Events
🔍 View All Events
Returns a list of upcoming events.

markdown
Copy
Edit
**Require Authentication**: false  
**Method**: GET  
**Route**: /api/events  
**Body**: none
✅ Success Response

css
Copy
Edit
**Status Code**: 200 OK  
**Body**:
{
  "events": [
    {
      "id": 1,
      "title": "Mountain Hike",
      "location": "Colorado Rocky Mountains",
      "date": "2025-07-10",
      "organizer": "JohnDoe"
    }
  ]
}
✏️ Create an Event
Creates a new event.

makefile
Copy
Edit
**Require Authentication**: true  
**Method**: POST  
**Route**: /api/events  
**Body**:
{
  "title": "Sunset Kayaking",
  "location": "Lake Tahoe",
  "date": "2025-08-05"
}
✅ Success Response

css
Copy
Edit
**Status Code**: 201 Created  
**Body**:
{
  "id": 2,
  "title": "Sunset Kayaking",
  "location": "Lake Tahoe",
  "date": "2025-08-05",
  "organizer": "JaneDoe"
}
💬 Comments
✍️ Add Comment to an Event
Adds a comment to an event.

bash
Copy
Edit
**Require Authentication**: true  
**Method**: POST  
**Route**: /api/events/:eventId/comments  
**Body**:
{
  "comment": "Looking forward to this!"
}
✅ Success Response

css
Copy
Edit
**Status Code**: 201 Created  
**Body**:
{
  "id": 1,
  "user": "JohnDoe",
  "comment": "Looking forward to this!"
}
⭐ Favorites
Manage favorite locations and events.

❤️ View Favorites
markdown
Copy
Edit
**Method**: GET  
**Route**: /api/favorites  
**Require Authentication**: true  
**Body**: none  
✅ Success Response

css
Copy
Edit
**Body**:
{
  "favorites": [
    {
      "id": 1,
      "location": "Rocky Mountains",
      "event": "Mountain Hike"
    }
  ]
}
➕ Add to Favorites
makefile
Copy
Edit
**Method**: POST  
**Route**: /api/favorites  
**Body**:
{
  "location": "Rocky Mountains"
}
❌ Remove from Favorites
bash
Copy
Edit
**Method**: DELETE  
**Route**: /api/favorites/:id  
✅ Success Response

css
Copy
Edit
**Body**:
{
  "message": "Successfully removed from favorites"
}
📌 Technical Notes
✔️ RESTful API for all core functionality.
✔️ JWT-based authentication for secure user sessions.
✔️ Database stores users, activities, locations, events, and comments.
✔️ React Frontend built as a SPA (Single Page Application).
✔️ Optional WebSockets for real-time messaging.