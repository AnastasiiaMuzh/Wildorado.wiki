## **USER AUTHENTICATION/AUTHORIZATION**

### **All Endpoints that Require Authentication**

## FRONTEND ROUTES

| Method | Route       | Description                                       |
|--------|-------------|---------------------------------------------------|
| GET    | `/`         | Displays the home page.                 |
| GET    | `/login`    | Displays the login form.                |
| POST   | `/login`    | Handles user authentication (login).    |
| GET    | `/signup`   | Displays the signup form.               |
| POST   | `/signup`   | Handles user registration.              |
| POST   | `/logout`   | Logs out the user.                      |
| GET    | `/profile`  | Logged-in user's profile.  |
| GET    | `/profile/edit` | Displays the profile edit form.     |
| PUT    | `/profile/edit` | Updates the user's profile.         |
| GET    | `/friends`  | Displays the user's friend list.        |
| POST   | `/friends/:userId`| Sends a friend request to another user.|
| DELETE | `/profile/:userId` | Deletes the currently authenticated user's profile.         |
| GET    | `/categories`| Lists all categories.                  |
|--------|-------------|---------------------------------------------------|


## **LOCATIONS**

