Consumers of the api can use cookie-based authentication using the `auth` endpoint.

## Cookie based Auth

Cookie based authentication is used by the [rtui](https://github.com/badleyy/rtui) browser-side single page application. Third party developers and native applications should use the token based authentication methods instead.

### GET /auth

To get the current user's information, consumers should make a `GET` request against the `auth` endpoint using the session token they have available.

**response**
```
HTTP/1.1 200 OK

{
  "username": "example",
  "email": "user@example.com",
  "last_login": "....",
  "full_name": "...."
}
```

### POST /Auth

In order for consumers of the api to get a session cookie, they need to send a `POST` request against the `auth` endpoint with the email and password of the user logging in.

**request**
```
{
  "email": "user@example.com",
  "password": "user@example.com"
}
```

**response**
```
HTTP/1.1 200 OK

{
  "username": "example",
  "email": "user@example.com",
  "last_login": "....",
  "full_name": "...."
}
```


## Token based authentication


... TODO ...