RTAPI is the server-side REST api of the raft raffle platform.


## Responses

RTAPI uses a standardized response data structure:

```
{
  "status": <string>,
  "message": <string>,
  "count": <number>,
  "total": <number>,
  "data": {
  }
}
```

key | notes
----- | -----
status | "success" or "failure"
message | the error message if one exists
count | the number of results in the data response
total | the total number of elements that exists ( most useful for skip take )
data | the data in json format

## Endpoints

The majority of requests made against the api should use `ContentType: application/json.`

### `Register`

see [registration](http://google.com).

### `Auth`

see [auth](http://google.com).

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
