A list of endpoints with data format documentation.

All responses are `application/json`.

- [x] `/`: welcome and stuff (response `text/html; charset=utf-8`)
- [x] `/signup`: user signup
  - request
    ```
    {
        "username": "john",
        "email": "hey@email.com",
        "password": "123456"
    }
    ```
  - will create user with `active=true`
  - response 201
    ```
    {
        "user": {
            "id": 123,
            "username": "john",
            "email": "hey@email.com",
            "token": "a1b2c3d4"
        }
    }
    ```
  - response 400
    ```
    {
        "status": "error",
        "detail": "error description"
    }
    ```
- [ ] `/admin`: manage users (authenticated)
- [x] `/users?active=true`: list of (active) guests
- [ ] `PUT /door/<id>`: ring (human) or open door (from RPI)
  (authenticated?)
  - request
    ```
    {
        "action": ['open', 'ring']
    }
    ```
  - will save door_id+timestamp (after 30 secs delete "rung" will
    become false)
  - response 201
    ```
    {
        "msg": "opening / ringing door / doorbell not being rung"
    }
    ```
  - response 401
    ```
    {
        "msg": "auth failed"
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
