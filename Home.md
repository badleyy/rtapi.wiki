RTAPI is the server-side REST api of the raft raffle platform.


## Responses

RTAPI uses a standardized response data structure:

```
{"status":{status},"message":{message},"count":{count},"total":{total},"data":{data}}
```

```
status - "success" or "failure"
message - the error message if one exists
count - the number of results in the data response
total - the total number of elements that exists ( most useful for skip take )
data - the data in json format 
```
## Authentication

RTAPI uses JWT for authenication

When you authenticate with the site, you will receive a jwt token

```
{"token":"eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIxIiwiaXNzIjoiaHR0cDpcL1wvMTkyLjE2OC4wLjEzXC9hdXRoIiwiaWF0IjoiMTQ0NjkxMzc3NSIsImV4cCI6IjE0NDY5MTczNzUiLCJuYmYiOiIxNDQ2OTEzNzc1IiwianRpIjoiZmEzOWVlNzhiMDk2MmY3M2NkODY5NzI2NmViNTYyZmEifQ.9-xrrJkiFqqWgwxBDqJwIBRB4125yK_CVHbCGXqJ4Rk"}
```

You will use that token in the `token` parameter for future requets. That token is valid for a single request. In the response you will get another token in the `Authorization` field of the header.

```
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIxIiwiaXNzIjoiaHR0cDpcL1wvMTkyLjE2OC4wLjEzXC9wcm9kdWN0cyIsImlhdCI6IjE0NDY5MTM5NjgiLCJleHAiOiIxNDQ2OTE3NTk3IiwibmJmIjoiMTQ0NjkxMzk5NyIsImp0aSI6ImJjZmRhMjhmNDM4YmRiNzdlMWRkYmM1ZjNiZGY2NjQ2In0.ASFzlLei2V_gekN_Niq8zsF5ZTBFR7jLELGdncZZS0U
```

## Requests

The majority of requests made against the api should use `ContentType: application/json.`

**Register**
```
POST - http://www.raft.com/register - register the user

Parameters:
firstName, lastName, emailAddress, username, password
```

**Auth**
```
GET - www.raft.com/auth - authenticates the user with the site

Parameters:
username, password
```

**Users**
```
GET - www.raft.com/user/products  - Gets the products for the account

Parameters
token
```

```
GET - www.raft.com/user - Gets the Users account information

Parameters
token
```

**Products**
```
GET - www.raft.com/products - Gets all available products

Parameters
skip, take, token
```

```
GET - www.raft.com/products/{product_id} - Gets the specific product information

Parameters
product_id, token
```

**Tickets**
```
POST - www.raft.com/tickets - purchase a ticket

Parameters
raffle_id, token
```

```
POST - www.raft.com/ticket/{ticket_id} - refunds a ticket

Parameters
ticket_id, token
```
