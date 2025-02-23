# Wildorado API Documentation

## User Authentication & Authorization

### All Endpoints that Require Authentication

All endpoints that require a current user to be logged in.

**Request:** Any endpoints that require authentication.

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

All endpoints that require authentication AND that the current role or is the permission(s).
**Request:** Endpoints that require proper authorization.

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

## User Authentication

## User & Profile API Documentation

### **1. Get the Current User**
Returns the currently logged-in user’s information.

- **Require Authentication:** ❌ No
- **Method:** `GET`
- **Route:** `/api/users/userId`
- **Body:** None

#### **Success Response**
- **Status Code:** `200 OK`
- **Headers:**
  - `Content-Type: application/json`
- **Body:**
```json
{
  "user": {
    "id": 1,
    "username": "Demo",
    "email": "demo@aa.io"
  }
}
```

#### **If No User is Logged In**
- **Status Code:** `200 OK`
- **Body:**
```json
{
  "user": null
}
```

---

### **2. Log In a User**
Logs in a user and returns their information.

- **Require Authentication:** ❌ No
- **Method:** `POST`
- **Route:** `/api/auth/login`
- **Headers:** `Content-Type: application/json`
- **Body:**
```json
{
  "email": "demo@aa.io",
  "password": "password"
}
```

#### **Success Response**
- **Status Code:** `200 OK`
- **Body:**
```json
{
  "user": {
    "id": 1,
    "username": "Demo",
    "email": "demo@aa.io"
  }
}
```

#### **Error: Invalid Credentials**
- **Status Code:** `401 Unauthorized`
- **Body:**
```json
{
  "message": "Invalid email or password."
}
```

---

### **3. Sign Up a New User**
Registers a new user and logs them in.

- **Require Authentication:** ❌ No
- **Method:** `POST`
- **Route:** `/api/auth/signup`
- **Headers:** `Content-Type: application/json`
- **Body:**
```json
{
  "username": "new_user",
  "email": "newuser@aa.io",
  "password": "securepassword"
}
```

#### **Success Response**
- **Status Code:** `201 Created`
- **Body:**
```json
{
  "user": {
    "id": 2,
    "username": "new_user",
    "email": "newuser@aa.io"
  }
}
```

#### **Error: User Already Exists**
- **Status Code:** `400 Bad Request`
- **Body:**
```json
{
  "message": "Email or username is already in use."
}
```

---

### **4. Get User Profile**
Returns detailed profile information of a specific user.

- **Require Authentication:** ❌ No
- **Method:** `GET`
- **Route:** `/api/users/:userId`
- **Body:** None

#### **Success Response**
- **Status Code:** `200 OK`
- **Body:**
```json
{
  "id": 1,
  "username": "Demo",
  "email": "demo@aa.io",
  "avatar": null,
  "bio": "I love hiking and adventure!",
  "interests": "Hiking, Camping, Climbing"
}
```

---

### **5. Update User Profile**
Allows users to update their profile information.

- **Require Authentication:** ✅ Yes
- **Method:** `PUT`
- **Route:** `/api/users/me`
- **Headers:** `Authorization: Bearer <token>`
- **Body:**
```json
{
  "avatar": "new_avatar_url",
  "bio": "Updated bio here.",
  "interests": "New interests"
}
```

#### **Success Response**
- **Status Code:** `200 OK`
- **Body:**
```json
{
  "id": 1,
  "username": "Demo",
  "email": "demo@aa.io",
  "avatar": "new_avatar_url",
  "bio": "Updated bio here.",
  "interests": "New interests"
}
```

#### **Error: Unauthorized**
- **Status Code:** `401 Unauthorized`
- **Body:**
```json
{
  "message": "Unauthorized. Please log in."
}
```

---

### **6. Get Friends List**
Retrieves a list of a user's friends.

- **Require Authentication:** ✅ Yes
- **Method:** `GET`
- **Route:** `/api/users/me/friends`
- **Headers:** `Authorization: Bearer <token>`
- **Body:** None

#### **Success Response**
- **Status Code:** `200 OK`
- **Body:**
```json
{
  "friends": [
    { "id": 2, "username": "Marnie" },
    { "id": 3, "username": "Bobbie" }
  ]
}
```

---

### **7. Send Friend Request**
Sends a friend request to another user.

- **Require Authentication:** ✅ Yes
- **Method:** `POST`
- **Route:** `/api/users/:userId/friends`
- **Headers:** `Authorization: Bearer <token>`
- **Body:** None

#### **Success Response**
- **Status Code:** `201 Created`
- **Body:**
```json
{
  "message": "Friend request sent successfully."
}
```

#### **Error: Already Friends**
- **Status Code:** `400 Bad Request`
- **Body:**
```json
{
  "message": "You are already friends."
}
```

---

### **8. Delete User Account**
Deletes the currently authenticated user's account. This action is irreversible.

- **Require Authentication:** ✅ Yes
- **Method:** `DELETE`
- **Route:** `/api/users/me`
- **Headers:** `Authorization: Bearer <token>`
- **Body:** None

#### **Success Response**
- **Status Code:** `200 OK`
- **Body:**
```json
{
  "message": "User account successfully deleted."
}
```

#### **Error: Unauthorized**
- **Status Code:** `401 Unauthorized`
- **Body:**
```json
{
  "message": "Unauthorized. Please log in."
}
```

#### **Error: User Not Found**
- **Status Code:** `404 Not Found`
- **Body:**
```json
{
  "message": "User not found."
}
```

---

