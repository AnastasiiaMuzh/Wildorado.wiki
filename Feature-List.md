# Wildorado Feature List:

## User Profiles _(Full CRUD)_
- **View Profile** _(User)_  
  View user details: username, email, interests, location, friends*, saved events, etc.
- **Create Profile (Sign Up)** _(Guest → User)_  
  - Register with minimal fields: username, email, password.  
  - After registration, users can complete their profile (photo, interests, bio).
- **Update Profile** _(User)_  
  - Edit profile details: avatar, interests, description, friends*.
- **Delete Profile** _(User)_  
  - Delete own account.

  *Friends — optional, see below.*

---

## Categories _(Read-Only)_
- **View All Categories**  
  - Display a list of predefined categories (Hiking, Biking, Rafting, etc.), each with an illustration/icon. 
  - Clicking on a category shows a list of corresponding locations.

  *(No CRUD operations, as categories are predefined.)*

---

## Locations _(Full CRUD for All Users)_
- **View All Locations**  
  - See a list of locations within a selected category (at least 10 pre-seeded).
- **Create Location** _(User)_  
  - Add a new location with details: name, description, photo, difficulty (Easy/Medium/Hard), etc.
- **Update Location** _(User)_  
  - Edit location details (only the author or open access if no restrictions are applied).
- **Delete Location** _(User)_  
  - Remove a location (only the author or general access — to be decided).

---

## Location Reviews _(Full CRUD)_
- **View Reviews**  
  - View all reviews for a location, including ratings and comments.
- **Create Review** _(user)_  
  - Leave a review with a rating (1–5) and text.
- **Update Review** _(User owner these reviews)_  
  - Edit own review.
- **Delete Review** _(User owner these reviews)_  
  - Remove own review.

---

## Events _(Full CRUD for Owner)_
- **View All Events**  
  - Display a general list of all created events or a calendar view (if implemented).
- **Create Event** _(User)_  
  - Create an event with category/location selection, date, time, description, maxParticipants, etc.
- **Update Event** _(User)_  
  - Edit only own event (title, time, description).
- **Delete Event** _(User)_  
  - Remove own event.

---

## Event Comments _(Chat-like)_
- **View Comments**  
  - View all comments in an event discussion.
- **Add Comment** _(User)_  
  - Write a comment (poll, suggestion, "I'm going too!").
- **Edit Comment** _(User)_  
  - Update own comment.
- **Delete Comment** _(User)_  
  - Remove own comment.

---

## (Optional) Favorites
- **View Favorites** _(User)_  
  - See a list of saved locations/events.
- **Add to Favorites** _(User)_  
  - Add a location or event to favorites.
- **Remove from Favorites** _(User)_  
  - Remove an item from favorites.

---

## (Optional) Friends
- **View Friends List** _(User)_  
  - See a list of added friends (if implementing social features).
- **Add Friend / Accept Friend Request**  
  - Send or accept a friend request.
- **Remove Friend**  
  - Remove a friend from the list.

---

## (Optional) Weather & Maps
- **View Weather Info** _(User)_  
  - Display weather for a selected location (via external API).
- **View Map** _(User)_  
  - Show a map (Google Maps / Leaflet) for a selected location.

---

## (Optional) Calendar UI  
- **View Events on Calendar**  
  - A visually appealing representation of events by date, either in the user profile or on a separate page.
