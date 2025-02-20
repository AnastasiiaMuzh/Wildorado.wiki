# Feature List

## User Profiles
- **View Profile** _(User/Admin)_  
  View user details: name, email, interests, saved activities, etc.
- **Create Profile (Sign Up)** _(Guest → User)_  
  Register with email, password, and username.
- **Update Profile** _(User)_  
  Edit profile details: interests, profile picture, location, bio (optional).
- **Delete Profile** _(User)_  
  Delete own account.

## Activities _(Admin Only)_
- **View All Activities**  
  List of available activity categories (Hiking, Kayaking, Climbing, etc.).
- **Create Activity**  
  Add a new activity category.
- **Update Activity**  
  Edit activity name/description.
- **Delete Activity**  
  Remove outdated or irrelevant activities.

## Locations _(Admin Only)_
- **View All Locations**  
  List of locations for each activity category.
- **Create Location**  
  Add a new location (name, description, best season, difficulty, etc.).
- **Update Location**  
  Edit location details (description, photos, access conditions).
- **Delete Location**  
  Remove closed or outdated locations.

## Events _(Users manage their own, Admin manages all)_
- **View All Events**  
  List of all upcoming or existing events (date, place, organizer).
- **Create Event** _(User)_  
  Create an event (select location, date, time, description).
- **Update Event** _(User/Admin)_  
  Edit an event (only by the creator or admin).
- **Delete Event** _(User/Admin)_  
  Remove an event (only by the creator or admin).

## Comments on Events
- **View Comments**  
  View all comments on an event.
- **Add Comment** _(User)_  
  Post a comment (questions, discussions, "I'm joining!").
- **Edit Comment** _(User/Admin)_  
  Edit own comment (admin can moderate).
- **Delete Comment** _(User/Admin)_  
  Remove own comment (admin can delete inappropriate ones).

## _(Optional)_ Favorites
- **View Favorites** _(User)_  
  View saved locations or events.
- **Add to Favorites** _(User)_  
  Save a location or event.
- **Remove from Favorites** _(User)_  
  Remove from favorites.

## _(Optional)_ Friends & Social Features
- **View Friends List** _(User)_  
  View added friends.
- **Add Friend** _(User)_  
  Send a friend request.
- **Accept/Reject Friend Request** _(User)_  
  Accept or decline a request.
- **Remove Friend** _(User)_  
  Remove a friend.

## _(Optional)_ Weather & Maps
- **View Weather Info** _(User)_  
  Show current weather for a location or event.
- **View Map** _(User)_  
  Display the location on a map (Google Maps / Leaflet).

---

# Technical Requirements  

## User Authentication & Authorization  
- Authentication system using **JWT or Session-based authentication**.  
- Role-based access control (**User/Admin**).  

## Database  
- Stores **Users, Activities, Locations, Events, and Comments**.  
- Relationships between entities properly structured for efficient querying.  

## RESTful API  
- **CRUD** endpoints for all main entities:  
  - **Users** – registration, profile management.  
  - **Activities** – categories of activities (managed by admin).  
  - **Locations** – places for activities (managed by admin).  
  - **Events** – user-created events (admin moderation).  
  - **Comments** – user-generated comments on events.  
- Secure API with **authentication middleware**.  

## Frontend  
- Built using **React SPA** or another suitable framework.  
- Client-side routing for seamless navigation.  

## (Optional) WebSockets  
- Real-time **chat** feature for event discussions.  
