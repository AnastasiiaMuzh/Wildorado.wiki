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



## **CATEGORIES**

| Method | Route       | Description                                       |
|--------|-------------|---------------------------------------------------|
| GET    | `/categories` | Lists all available categories.                 |
| GET    | `/categories/:id`| Displays list of a specific category.        |


## ** LOCATIONS**

| Method | Route       | Description                                       |
|--------|-------------|---------------------------------------------------|
| GET    | `/api/locations`    | Displays all locations with optional pagination and filters.|
| GET    | `/api/locations/filtered`| Displays all locations with optional filters and pagination.|
| GET    | `/api/locations/owned` | Displays all locations created by the currently logged-in user.|
| GET    | `/api/locations/:id`   | Displays the details of a location specified by its ID.                 |
| POST   | `/api/locations/new`   | Creates and returns a new location.            |
| PUT    | `/api/locations/:id` | Updates and returns an existing location.        |
| DELETE | `/api/locations/:id` | Deletes an existing location.        |


## **LOCATION IMAGES**

| Method | Route       | Description                                       |
|--------|-------------|---------------------------------------------------|
| GET    | `/api/reviews/:reviewId/images`    | Displays all images for review.|
| GET    | `/api/reviews/:reviewId/images/:imageId`    | Displays details of one image by ID.|
| POST   | `/api/locations/:id/images`   | Adds an image to a location.|
| PUT    | `/api/locations/:id/images/:imageId` | Updates an existing image for a location.|
| DELETE | `/api/locations/:id/images/:imageId` | Deletes an image from a location.|


## **REVIEWS**

| Method | Route       | Description                                       |
|--------|-------------|---------------------------------------------------|
| GET    | `/api/locations/:locationId/reviews`    | Displays all reviews.|
| GET    | `/api/reviews/:reviewId`    | Displays details of one reviews by ID|
| POST   | `/api/locations/:locationId/reviews`   | Creates a new review for a location.|
| PUT    | `/api/reviews/:reviewId` | Updates an existing review.|
| DELETE | `/api/reviews/:reviewId` | Deletes a review.|


## **EVENTS**

| Method | Route       | Description                                       |
|--------|-------------|---------------------------------------------------|
| GET    | `/api/events`    | Displays a list of all events..|
| GET    | `/api/events/:eventId`    | Displays detailed information about a specific event.|
| POST   | `/api/events/new`   | Creates a new event at a specific location.|
| PUT    | `/api/events/:eventId` | Updates an existing event. |
| DELETE | `/api/events/:eventId` | Deletes an existing event.|


## **EVENT COMMENTS**

| Method | Route       | Description                                       |
|--------|-------------|---------------------------------------------------|
| GET    | `/api/events/:eventId/comments`    | Displays all comments for a specific event.|
| GET    | `/api/events/:eventId/comments/:commentId`    | Displays details of a specific comment.|
| POST   | `//api/events/:eventId/comments` | Adds a comment to a specific event. |
| DELETE | `/api/events/:eventId/comments/:commentId` |Deletes a comment from an event. |


## **FRIENDSHIPS**

| Method | Route       | Description                                       |
|--------|-------------|---------------------------------------------------|
| POST   | `/api/friendships`    | Sends a friend request to another user.|
| GET    | `/api/friendships/requests`    | Displays  a list of incoming and outgoing friend requests.|
| PUT    | `/api/friendships/:friendshipId/accept` | Accepts a friend request. |
| DELETE | `/api/friendships/:friendshipId/reject` | Rejects a friend request.|
| GET    | `/api/friendships/friends`    | Displays the list of friends for the current user.|
| DELETE | `/api/friendships/:friendshipId` | Removes a user from the friends list.|
| PUT    | `/api/friendships/:friendshipId/block` | Blocks a user.|