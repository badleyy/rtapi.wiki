## Cookie based authenciation

### Authenication

Make a post request to the following api endpoint

```
POST /authc HTTP/1.1
Host: www.raft.com

username=bakeshow&password=bakeshow
```

To log the user out of the application make a request to

```
/logout
```

## Token based authentication

RTAPI uses JWT tokens to authenticate the request.

### Authenication

In order for consumers of the api to get a jwt token, they need to send a `POST` request against the `auth` endpoint with the email and password of the user logging in.

**request**
```
POST /autht HTTP/1.1
HOST: www.raft.com
...
...
username=bakeshow&password=bakeshow
```

**response**
```
HTTP/1.1 200 OK
...
...
{"token":"eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIxIiwiaXNzIjoiaHR0cDpcL1wvMTkyLjE2OC4wLjEzXC9hdXRoIiwiaWF0IjoiMTQ0NjkxMzc3NSIsImV4cCI6IjE0NDY5MTczNzUiLCJuYmYiOiIxNDQ2OTEzNzc1IiwianRpIjoiZmEzOWVlNzhiMDk2MmY3M2NkODY5NzI2NmViNTYyZmEifQ.9-xrrJkiFqqWgwxBDqJwIBRB4125yK_CVHbCGXqJ4Rk"}
```

### Authorization

You will use that token in the `token` parameter for future requests that require authorization. That token is valid for a single request. In the response you will get another token in the `Authorization` field of the header.

```
http://www.raft.com/products?token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIxIiwiaXNzIjoiaHR0cDpcL1wvMTkyLjE2OC4wLjEzXC9hdXRoIiwiaWF0IjoiMTQ0NjkxMzg4MiIsImV4cCI6IjE0NDY5MTc0ODIiLCJuYmYiOiIxNDQ2OTEzODgyIiwianRpIjoiMDg2YmU0NTQwMzFlNDM4NjE5NzBjNjY5NTJkNzJkNzgifQ.D4ish_G1v-CCJ0pD3GM7bYj2NC00TGC3jqFAWsb8o4Y
```

The token will only be valid for 1 request. You will receive another token in the `Authorization` field of the response header

```
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIxIiwiaXNzIjoiaHR0cDpcL1wvMTkyLjE2OC4wLjEzXC9wcm9kdWN0cyIsImlhdCI6IjE0NDY5MTM5NjgiLCJleHAiOiIxNDQ2OTE3NTk3IiwibmJmIjoiMTQ0NjkxMzk5NyIsImp0aSI6ImJjZmRhMjhmNDM4YmRiNzdlMWRkYmM1ZjNiZGY2NjQ2In0.ASFzlLei2V_gekN_Niq8zsF5ZTBFR7jLELGdncZZS0U


```