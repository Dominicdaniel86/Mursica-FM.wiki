This section documents the backend APIs available in the Mursica-FM project. These APIs provide functionality for authentication, Spotify integration, and administrative controls. Below is an overview of the endpoints, their purposes, and how to interact with them.

---

### **Admin APIs**

---

### **Authentication APIs**

#### `GET /api/auth/confirm-email`

- **Description:** Confirms a user's email address using a verification token sent via email during registration. This endpoint is typically triggered by clicking the verification link in the email. Upon success or failure, the user is redirected to a corresponding static HTML page indicating the result.
- **Query Parameters:**
  - `token` (string) - The email confirmation token.
- **Response:**
  - **On success**: Redirects to `/static/html/email-validation/validation-success.html`
  - **On failure**: Redirects to `/static/html/email-validation/validation-failure.html`

#### `POST /api/auth/login`

- **Description:** Authenticates a user with a provided username, email, and password. Upon successful login, a JWT token is returned along with user information. Either the `username` or `email` must be provided to identify the user, along with the correct `password`.
- **Required Body:**
  ```json
  {
    "username": "string", // optional if email is provided
    "email": "string",    // optional if username is provided
    "password": "string"
  }
  ```
- **Response:**
  - `200 OK`: Login was successful. Returns a JWT token and user details.
  ```json
  {
    "message": "Login successful!",
    "token": "jwt-token-string",
    "user": {
      "name": "string",
      "email": "string"
    }
  }
  ```
  - `400 Bad Request`: One or more input parameters are invalid.
  - `403 Forbidden`: Login failed due to an incorrect password or the account has not been verified.
  - `404 Not Found`: No account was found matching the provided username/email.
  - `500 Internal Server Error`: An unexpected error occurred during login.

#### `POST /api/auth/logout`

- **Description:** Logs out a user by invalidating the provided authentication token. Either the `username` or `email` must be provided along with the token. This action ensures that the session associated with the token is terminated.
- **Required Body:**
  ```json
  {
    "username": "string", // optional if email is provided
    "email": "string",    // optional if username is provided
    "token": "string"
  }
  ```
- **Response:**
  - `200 OK`: Logout was successful. The token has been invalidated. A simple confirmation message gets returned.
  - `400 Bad Request`: The provided parameters are invalid.
  `403 Forbidden`: The provided credentials are incorrect, the account is not verified, or the token is invalid.
  - `404 Not Found`: The user or token was not found.
  - `500 Internal Server Error`:  An unexpected error occurred during logout.

#### `POST /api/auth/register`

- **Description:** Registers a new user account with a provided username, email, and password. Upon successful registration, a validation email is sent to the user.
- **Required Body:**
  ```json
  {
    "username": "string",
    "email": "string",
    "password": "string",
  }
  ```
- **Response:**
  - `200 OK`: Registration was successful. A confirmation message is returned and a validation email is sent.
  - `400 Bad Request`: The input parameters are invalid or the user already exists. The response includes a relevant error message.
  - `409 Conflice`: A user with this name or email already exists.
  - `500 Internal Server Error`:  An unexpected error occurred during registration.

#### `POST /api/auth/resend-verification`

- **Description:** Resends a verification email to the specified user. This is useful when a user has not yet verified their account but has already registered. Only unverified users can request a new verification email.
- **Required Body:**
  ```json
  {
    "username": "string"
  }
  ```
- **Response:**
  - `200 OK`: The verification email was sucessfully resent. Returns a simple confirmation message.
  - `400 Bad Request`: The provided username is invalid.
  - `404 Not Found`: No user was found with the given username.
  - `409 Conflict`: The user has already verified their email address.
  - `500 Internal Server Error`: An unexpected error occurred while processing the request.

---

### **Authentication - Spotify APIs**

#### `GET /api/auth/spotify/login`

- **Description:** Initiates the Spotify authentication process for a logged-in user. This endpoint validates the user session via cookies and redirects the user to Spotify's login and authorization page. This is the first step in connecting a user's Spotify account to the Mursica-FM service.
- **Response:**
- `302 Found`: Redirects to Spotify's login/authorization page.
- `400 Bad Request`: One or more cookies are missing or invalid.
- `403 Forbidden`: The user's session is invalid, expired, or the user is not verified.
- `404 Not Found`: User does not exist in the database.
- `500 Internal Server Error`: An unexpected error occurred during token validation or redirect preparation.

#### `GET /api/auth/spotify/callback`

- **Description:** Handles the callback from Spotify after user authorization. This endpoint validates the returned OAuth `state` and `code` parameters, then completes the authorization process by exchanging the code for Spotify access tokens. On success, the user is redirected to the admin dashboard.
- **Query Parameters:**
  - `code` (string) - The authorization code returned by Spotify.
  - `state` (string) - The original state parameter to prevent CSRF attacks.
- **Response:**
  - `302 Found:` Redirects to `/static/html/admin.html` on success.
  - `302 Found:` Redirects to a URL with an error message if validation or authorization fails. The errors may include internal errors or problems with state validation.

---

### **Tracks APIs**

---

This API documentation provides a high-level overview of the backend endpoints. For more details on the implementation, refer to the source code in the `src/api/` directory.
