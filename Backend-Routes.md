## `/api`
### user
- **`/users/`**
    - `GET`
        - Get a list of users
- **`/users/<int:id>`**
    - `GET`
        - Get a user by id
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

### concierge routes










