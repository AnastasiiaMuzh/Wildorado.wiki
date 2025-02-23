## **USER AUTHENTICATION/AUTHORIZATION**

### **All Endpoints that Require Authentication**

## FRONTEND ROUTES

| Method | Route       | Description                                       |
|--------|-------------|---------------------------------------------------|
| GET    | `/`         | This page displays the home page.                 |
| GET    | `/login`    | This page displays the login form.                |
| POST   | `/login`    | This page handles user authentication (login).    |
| GET    | `/signup`   | This page displays the signup form.               |
| POST   | `/signup`   | This page handles user registration.              |
| POST   | `/logout`   | This page logs out the user.                      |
| GET    | `/profile`  | This page displays the logged-in user's profile.  |
| GET    | `/profile/edit` | This page displays the profile edit form.     |
| PUT    | `/profile/edit` | This page updates the user's profile.         |
| GET    | `/friends`  | This page displays the user's friend list.        |
| GET    | `/locations`| This page lists all available locations.          |
| GET    | `/locations/:id` | This page displays location details.         |
| GET    | `/categories`| This page lists all categories.                  |
