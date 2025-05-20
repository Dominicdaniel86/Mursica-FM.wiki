This section documents the backend APIs available in the Mursica-FM project. These APIs provide functionality for authentication, Spotify integration, and administrative controls. Below is an overview of the endpoints, their purposes, and how to interact with them.

---

### **Admin APIs**

---

### **Admin Control**

#### `PUT /api/admin/control/play`

- **Description:** Plays or resumes the current track in the Spotify player. This endpoint requires authentication and an active session.
- **Required Body:**
  ```json
  {
    "username": "string", // optional if email is provided
    "email": "string",    // optional if username is provided
    "token": "string"
  }
  ```
- **Response:**
  - `200 OK`: Track successfully started playing. Returns a simple confirmation message.
  - `400 Bad Request`: The provided parameters are invalid.
  - `401 Unauthorized`: No OAuth token found for the user.
  - `403 Forbidden`: The session is invalid or the user lacks necessary permissions.
  - `404 Not Found`: The user was not found.
  - `500 Internal Server Error`: An unexpected error occurred while playing the track.

#### `PUT /api/admin/control/stop`

- **Description:** Pauses the currently playing track in the Spotify player. This endpoint requires authentication and an active session.
- **Required Body:**
  ```json
  {
    "username": "string", // optional if email is provided
    "email": "string",    // optional if username is provided
    "token": "string"
  }
  ```
- **Response:**
  - `200 OK`: Track successfully paused. Returns a simple confirmation message.
  - `400 Bad Request`: The provided parameters are invalid.
  - `401 Unauthorized`: No OAuth token found for the user.
  - `403 Forbidden`: The session is invalid or the user lacks necessary permissions.
  - `404 Not Found`: The user was not found.
  - `500 Internal Server Error`: An unexpected error occurred while pausing the track.

#### `POST /api/admin/control/skip`

- **Description:** Skips the currently playing track and moves to the next track in the queue. This endpoint requires authentication and an active session.
- **Required Body:**
  ```json
  {
    "username": "string", // optional if email is provided
    "email": "string",    // optional if username is provided
    "token": "string"
  }
  ```
- **Response:**
  - `200 OK`: Track successfully skipped. Returns a simple confirmation message.
  - `400 Bad Request`: The provided parameters are invalid.
  - `401 Unauthorized`: No OAuth token found for the user.
  - `403 Forbidden`: The session is invalid or the user lacks necessary permissions.
  - `404 Not Found`: The user was not found.
  - `500 Internal Server Error`: An unexpected error occurred while skipping the track.

#### `GET /api/admin/control/volume`

- **Description:** Retrieves the current volume level of the Spotify player. This endpoint requires authentication and an active session.
- **Required Body:**
  ```json
  {
    "username": "string", // optional if email is provided
    "email": "string",    // optional if username is provided
    "token": "string"
  }
  ```
- **Response:**
  - `200 OK`: Successfully retrieved the current volume. Returns the volume level as a string.
  - `400 Bad Request`: The provided parameters are invalid.
  - `401 Unauthorized`: No OAuth token found for the user.
  - `403 Forbidden`: The session is invalid or the user lacks necessary permissions.
  - `404 Not Found`: The user was not found.
  - `500 Internal Server Error`: An unexpected error occurred while retrieving the volume.

#### `PUT /api/admin/control/volume`

- **Description:** Changes the volume level of the Spotify player. This endpoint requires authentication and an active session.
- **Required Body:**
  ```json
  {
    "username": "string", // optional if email is provided
    "email": "string",    // optional if username is provided
    "token": "string"
  }
  ```
- **Query Parameters:**
  - `volume` (string) - The desired volume level (typically a number between 0-100).
- **Response:**
  - `200 OK`: Volume successfully changed. Returns a simple confirmation message.
  - `400 Bad Request`: The provided parameters are invalid.
  - `401 Unauthorized`: No OAuth token found for the user.
  - `403 Forbidden`: The session is invalid or the user lacks necessary permissions.
  - `404 Not Found`: The user was not found.
  - `500 Internal Server Error`: An unexpected error occurred while changing the volume.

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

### **Session & Guest APIs**

#### `POST /api/admin/session/start`

- **Description:** Starts a new session for the authenticated admin user. A session is required for controlling Spotify playback and managing the radio station. Only one active session per user is allowed.
- **Required Body:**
  ```json
  {
    "username": "string", // optional if email is provided
    "email": "string",    // optional if username is provided
    "token": "string"
  }
  ```
- **Response:**
  - `200 OK`: Session successfully started. Returns a session token.
  ```json
  {
    "message": "Session started",
    "token": "session-token-string"
  }
  ```
  - `400 Bad Request`: The provided parameters are invalid.
  - `403 Forbidden`: The user's authentication is invalid or the user lacks necessary permissions.
  - `404 Not Found`: The user was not found.
  - `409 Conflict`: A session for this user already exists.
  - `500 Internal Server Error`: An unexpected error occurred while creating the session.

#### `POST /api/admin/session/stop`

- **Description:** Stops the currently active session for the authenticated admin user. This will end the radio broadcast and disconnect the Spotify playback control.
- **Required Body:**
  ```json
  {
    "username": "string", // optional if email is provided
    "email": "string",    // optional if username is provided
    "token": "string"
  }
  ```
- **Response:**
  - `200 OK`: Session successfully stopped. Returns a simple confirmation message.
  - `400 Bad Request`: The provided parameters are invalid.
  - `403 Forbidden`: The user's authentication is invalid or the user lacks necessary permissions.
  - `404 Not Found`: The user or active session was not found.
  - `500 Internal Server Error`: An unexpected error occurred while stopping the session.

#### `POST /api/guest/join`

- **Description:** Allows a guest user to join an active session using a session ID. This endpoint creates a guest entry in the session and returns a guest token for subsequent authentication.
- **Required Body:**
  ```json
  {
    "sessionId": "string",
    "username": "string"
  }
  ```
- **Response:**
  - `200 OK`: Guest successfully joined the session. Returns a guest token and session details.
  ```json
  {
    "message": "Guest joined successfully!",
    "guestToken": "guest-token-string",
    "username": "string",
    "sessionId": "string"
  }
  ```
  - `400 Bad Request`: One or more required parameters are missing or invalid.
  - `404 Not Found`: The specified session was not found.
  - `409 Conflict`: A guest with the same username already exists in this session.
  - `500 Internal Server Error`: An unexpected error occurred while processing the request.

#### `POST /api/guest/leave`

- **Description:** Allows a guest user to leave a session they previously joined. This endpoint removes the guest from the session and invalidates their guest token.
- **Required Body:**
  ```json
  {
    "username": "string",
    "sessionId": "string",
    "guestToken": "string"
  }
  ```
- **Response:**
  - `200 OK`: Guest successfully left the session. Returns a simple confirmation message.
  - `400 Bad Request`: One or more required parameters are missing or invalid.
  - `401 Unauthorized`: The provided guest token is invalid or has expired.
  - `404 Not Found`: The specified guest or session was not found.
  - `500 Internal Server Error`: An unexpected error occurred while processing the request.

### **Tracks APIs**

#### `GET /api/tracks/search`

- **Description:** Searches for tracks in Spotify based on a provided track title. This endpoint supports both admin and guest authentication.
- **Required Body:**
  ```json
  {
    "username": "string", // optional if email is provided
    "email": "string",    // optional if username is provided
    "token": "string"     // can be admin token or guest token
  }
  ```
- **Query Parameters:**
  - `trackTitle` (string) - The title of the track to search for.
- **Response:**
  - `200 OK`: Successfully retrieved tracks. Returns a JSON object containing an array of tracks.
  ```json
  {
    "tracks": [
      {
        // track data from Spotify API
      }
    ]
  }
  ```
  - `400 Bad Request`: The provided parameters are invalid.
  - `401 Unauthorized`: The provided token is invalid.
  - `404 Not Found`: No tracks found for the given title.
  - `500 Internal Server Error`: An unexpected error occurred during the search.

#### `POST /api/tracks/select`

- **Description:** Selects a track to add to the session wishlist. This endpoint supports both admin and guest authentication.
- **Required Body:**
  ```json
  {
    "token": "string",           // admin token or guest token
    "username": "string",        // optional if email is provided
    "email": "string",           // optional if username is provided
    "sessionId": "string",       // the ID of the current session
    "trackId": "string",         // Spotify track ID
    "trackTitle": "string",      // title of the track
    "trackArtist": "string",     // artist of the track
    "trackAlbum": "string",      // album of the track
    "trackCoverURL": "string",   // URL to the track cover image
    "trackDuration": "number"    // duration of the track in milliseconds
  }
  ```
- **Response:**
  - `200 OK`: Track successfully added to wishlist. Returns a simple confirmation message.
  - `400 Bad Request`: One or more required parameters are missing or invalid.
  - `401 Unauthorized`: No OAuth token found or the provided token is invalid.
  - `500 Internal Server Error`: An unexpected error occurred while adding the track to the wishlist.

---

This API documentation provides a high-level overview of the backend endpoints. For more details on the implementation, refer to the source code in the `src/` directory.
