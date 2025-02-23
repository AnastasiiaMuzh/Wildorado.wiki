# Wildorado API Documentation

## **USER AUTHENTICATION/AUTHORIZATION**

### **All Endpoints that Require Authentication**

All endpoints that require a current user to be logged in.

#### **Request:**
Any endpoints that require authentication.

#### **Error Response: Require Authentication**
- **Status Code:** `401 Unauthorized`

**Headers:**
```json
Content-Type: application/json
```

**Body:**
```json
{
  "message": "Authentication required"
}
```

### **All Endpoints that Require Proper Authorization**

All endpoints that require authentication AND that the current user has the proper permissions.

#### **Request:**
Endpoints that require proper authorization.

#### **Error Response: Require Proper Authorization**
- **Status Code:** `403 Forbidden`

**Headers:**
```json
Content-Type: application/json
```

**Body:**
```json
{
  "message": "Unauthorized"
}
```

---

## **User Authentication**

### **1. Get the Current User**
Returns the information of the currently logged-in user.

- **Require Authentication:** ✅ Yes
- **Method:** `GET`
- **Route:** `/api/users/me`

**Headers:**
```json
Authorization: Bearer <token>
```

**Success Response:**
- **Status Code:** `200 OK`

**Body:**
```json
{
  "id": 1,
  "username": "Demo",
  "email": "demo@aa.io",
  "avatar": "https://example.com/avatar.jpg",
  "bio": "I love hiking!",
  "interests": "Hiking, Camping"
}
```

#### **Error: User Not Logged In**
- **Status Code:** `401 Unauthorized`

**Body:**
```json
{
  "message": "Authentication required"
}
```

---

### **2. Log In a User**
Logs in a user and returns their information.

- **Require Authentication:** ❌ No
- **Method:** `POST`
- **Route:** `/api/auth/login`

**Headers:**
```json
Content-Type: application/json
```

**Body:**
```json
{
  "email": "demo@aa.io",
  "password": "password"
}
```

**Success Response:**
- **Status Code:** `200 OK`

**Body:**
```json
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

#### **Error: Invalid Credentials**
- **Status Code:** `401 Unauthorized`

**Body:**
```json
{
  "message": "Invalid email or password."
}
```

#### **Error: User Not Found**
- **Status Code:** `404 Not Found`

**Body:**
```json
{
  "message": "User not found."
}
```

---

### **3. Sign Up a New User**
Registers a new user and logs them in.

- **Require Authentication:** ❌ No
- **Method:** `POST`
- **Route:** `/api/auth/signup`

**Headers:**
```json
Content-Type: application/json
```

**Body:**
```json
{
  "username": "new_user",
  "email": "newuser@aa.io",
  "password": "securepassword"
}
```

**Success Response:**
- **Status Code:** `201 Created`

**Body:**
```json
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

#### **Error: User Already Exists**
- **Status Code:** `400 Bad Request`

**Body:**
```json
{
  "message": "Email or username is already in use."
}
```

#### **Error: Invalid Data**
- **Status Code:** `400 Bad Request`

**Body:**
```json
{
  "message": "Password must be at least 6 characters long."
}
```

---

### **4. Delete User Profile**
Deletes the currently authenticated user's profile. This action is irreversible.

- **Require Authentication:** ✅ Yes
- **Method:** `DELETE`
- **Route:** `/api/users/me`

**Headers:**
```json
Authorization: Bearer <token>
```

**Body:** `None`

**Success Response:**
- **Status Code:** `200 OK`

**Body:**
```json
{
  "message": "User profile successfully deleted."
}
```

#### **Error: Unauthorized**
- **Status Code:** `401 Unauthorized`

**Body:**
```json
{
  "message": "Unauthorized. Please log in."
}
```

#### **Error: User Not Found**
- **Status Code:** `404 Not Found`

**Body:**
```json
{
  "message": "User not found."
}
```

