API auth uses django-rest-auth, which uses django-allauth for registration.

## Endpoints
- /auth/v1/registration/ (post)
- /auth/v1/login/ (post)
- /auth/v1/logout/ (post)

## Routes

### /auth/v1/registration/

Send a post request with account info to register a new account. Username (unique), email (unique), password1/password2 must be the same.

```
{
    "username": "",
    "email": "",
    "password1": "",
    "password2": ""
}
```

- If registration is successful, will send `201 Created` and json object with token.
- If not successful, will send `400 Bad Request` with json object where [key]:[value] is [field with issue]:[array/list of messages about the issues]

### /auth/v1/login/

Send a post request with account info to login with.

```
{
    "username": "",
    "password": ""
}
```

- if login is successful, will send `200 OK` and json object with token.
- if not successful, will send `400 Bad Request` with json object where [key]:[value] is [field with issue]:[array/list of messages about the issues] (currently just "unable to login" and no other info)

### /auth/v1/logout/

Send a post request (no data required)

- sends `200 OK` and json object with "successfully logged out" message