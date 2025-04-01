This section documents the backend APIs available in the Mursica-FM project. These APIs provide functionality for authentication, Spotify integration, and administrative controls. Below is an overview of the endpoints, their purposes, and how to interact with them.

---

#### **Authentication APIs**

##### `GET /api/auth/spotify/callback`

- **Description:** Handles the Spotify OAuth callback after user login. Validates the state parameter to prevent CSRF attacks and exchanges the authorization code for an access token.
- **Usage:** This endpoint is called automatically by Spotify after the user logs in.
- **Response:**
    - Redirects the user to `/static/html/admin.html` on success.
    - Redirects with an error query parameter (`state_mismatch`) if the state validation fails.

##### `POST /api/auth/spotify/logout`

- **Description:** Logs the user out by invalidating their session and clearing any stored tokens.
- **Usage:** Call this endpoint to log out the current user.
- **Response:**
    - `200 OK`: Returns a success message indicating the user has been logged out.
    - `500 Internal Server Error`: Returns an error message if the logout process fails.

---

#### **Admin Control APIs**

##### `POST /api/admin/control/skip`

- **Description:** Skips the currently playing track on the Spotify player.
- **Usage:** Call this endpoint to skip to the next track. Requires a valid Spotify OAuth token.
- **Response:**
    - `200 OK`: Returns a success message indicating the track was skipped.
    - `500 Internal Server Error`: Returns an error message if the operation fails.

##### `GET /api/admin/control/volume`

- **Description:** Retrieves the current playback volume of the Spotify player.
- **Usage:** Call this endpoint to get the current volume level. Requires a valid Spotify OAuth token.
- **Response:**
    - `200 OK`: Returns the current volume as a string.
    - `500 Internal Server Error`: Returns an error message if the operation fails.

##### `PUT /api/admin/control/volume`

- **Description:** Changes the playback volume of the Spotify player.
- **Usage:** Call this endpoint with a `volume` query parameter to set the desired volume level. Requires a valid Spotify OAuth token.
- **Query Parameters:**
    - `volume` (string): The desired volume level (e.g., `50` for 50%).
- **Response:**
    - `200 OK`: Returns a success message indicating the volume was changed.
    - `500 Internal Server Error`: Returns an error message if the operation fails.

---

#### **Spotify Player APIs**

##### `POST /api/admin/control/play`

- **Description:** Starts playback of the currently active track on the Spotify player.
- **Usage:** Call this endpoint to resume playback. Requires a valid Spotify OAuth token.
- **Response:**
    - `200 OK`: Returns a success message indicating playback has started.
    - `500 Internal Server Error`: Returns an error message if the operation fails.

##### `POST /api/admin/control/pause`

- **Description:** Pauses playback of the currently active track on the Spotify player.
- **Usage:** Call this endpoint to pause playback. Requires a valid Spotify OAuth token.
- **Response:**
    - `200 OK`: Returns a success message indicating playback has been paused.
    - `500 Internal Server Error`: Returns an error message if the operation fails.

---

#### **General APIs**

##### `GET /api`

- **Description:** A simple test endpoint to verify that the backend is running.
- **Usage:** Call this endpoint to check the backend's availability.
- **Response:**
    - `200 OK`: Returns a message saying "Hello from the backend!".

---

This API documentation provides a high-level overview of the backend endpoints. For more details on the implementation, refer to the source code in the `src/api/` directory.