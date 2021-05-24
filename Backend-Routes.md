## `/api`
### user
- **`/users/`**
    - `GET`
        - Get a list of users
- **`/users/<int:id>`**
    - `GET`
        - Get a user by id

### concierge routes
- **`/concierge/day/<int:id>`**
    - `GET`
        - Get activities for a given day

- **`/concierge/activites/<int:id>`**
    - `GET`
        - Get music styles for a given activity

- **`/concierge/playlists/<int:id>`**
    - `GET`
        - Get songs for a given playlist

- **`/concierge/songs/`**
    - `GET`
        - Get all songs for a given playlist

- **`/concierge/songs/<int:id>`**
    - `GET`
        - Get an individual song




### auth_routes
- **`/auth/`**
    - `GET`
        - authenticates a user
- **`/auth/login`**
    - `POST`
        - Logs a user in
- **`/auth/logout`**
    - `POST`
        - Logs a user out
- **`/auth/signup`**
    - `POST`
        - Creates a new user and logs them in
- **`/auth/unauthorized`**
    - `GET`
        - Returns unauthorized JSON when flask-login authentication fails












