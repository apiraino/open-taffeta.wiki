A list of endpoints with data format documentation.

All responses are `application/json`.

- [x] `/`: welcome and stuff (response `text/html; charset=utf-8`)
- [x] `/signup`: user signup
  - request
    ```
    {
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
        "user": {
            "id": 123,
            "email": "hey@email.com",
            "token": "a1b2c3d4"
        }
    }
    ```
- [ ] `/admin`: manage users (authenticated)
- [x] `/users?active=true`: list of (active) guests
- [x] `POST /door/<id>`: open door (from RPI) (authenticated)
  - after 60 secs the door will close again
  - response 201
    ```
    {
        "msg": "Buzzing door ..."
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
    -H "authorization: Bearer xxx"
```
