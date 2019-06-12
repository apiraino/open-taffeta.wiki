A list of endpoints with data format documentation.

All responses are `application/json`.

Authorization tokens: for every signup and login a new token will be generated. Auth tokens (max 5 per user) are rotated on a temporal basis.

- [x] `/`: welcome and stuff (response `text/html; charset=utf-8`)
- [x] `/signup`: user signup
  - request
    ```
    {
        "email": "hey@email.com",
        "password": "123456"
    }
    ```
  - will create user with `is_active=false`
  - response 201
    ```
    {
      "auth": {
        "client_id": "client-type-web",
        "exp": "2019-12-09T14:54:47",
        "token": "xxx",
        "user_id": 2
      },
      "user": {
        "email": "user1@domain.com",
        "id": 2,
        "is_active": false,
        "role": "user"
      }
    }
    ```
  - response 400/422
    ```
    {
        "status": "error",
        "detail": "error description"
    }
    ```
- [x] `/login`: user login
  - request
    ```
    {
        "email": "hey@email.com",
        "password": "123456"
    }
    ```
  - response 201
    ```
    {
      "auth": {
        "client_id": "client-type-web",
        "exp": "2019-12-09T14:54:47",
        "token": "xxx",
        "user_id": 2
      },
      "user": {
        "email": "user1@domain.com",
        "id": 2,
        "is_active": false,
        "role": "user"
      }
    }
    ```
- [x] `/users/:id`: user detail
    - response 200
    ```
    {
      "user": {
        "email": "user1@domain.com",
        "id": 2,
        "is_active": false,
        "role": "user"
      }
    }
    ```
- [x] `/admin`: manage users (authenticated, admins only)
- [x] `/users?active=true`: list of (active) guests
  - response 200
    ```
    {
        "users": [
            {
                "id": 123,
                "email": "user123@domain.com",
                "is_active": true,
                "role": "user"
            },
            {
                "id": 456,
                "email": "user456@domain.com",
                "is_active": true,
                "role": "user"
            },
        ]

    }
    ```
- [x] `/users/:id`: detail for a user
  - response 200
    ```
    {
        "user": {
            "id": 123,
            "email": "user123@domain.com",
            "is_active": true,
            "role": "user"
        },
    }
    ```
- [x] `POST /door/<id>`: open door (from RPI) (authenticated)
  - after 60 secs the door will close again
  - response 201
    ```
    {
        "status": "OK"
        "detail": "Buzzing door 123: success",
    }
    ```
  - response 401
    ```
    {
        "status": "error"
        "detail": "An error occurred...",
    }
    ```
- [x] `POST /door`: CRUD for doors
  - response 201
    ```
    {
        "id": "123",
        "creation_ts": "1533849560"
    }
    ```
- [x] `DELETE /door/<id>`: delete a door
  - response 204

### Examples

#### Signup
```
curl -X POST https://localhost:8080/signup \
    -H "Content-Type: application/json" \
    -d '{"username":"my_username", "email":"user@mydomain.com", "password":"123456"}'
```

#### Buzz door
```
curl -X POST https://localhost:8080/door/1 \
    -H "Content-Type: application/json" \
    -H "authorization: xxx"
```
