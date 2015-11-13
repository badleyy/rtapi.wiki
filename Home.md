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

## `Register`

see [registration](https://github.com/badleyy/rtapi/wiki/Registration).

## `Auth`

see [authentication](https://github.com/badleyy/rtapi/wiki/Authentication).

## `User`

#### `GET /users/:id`

Gets the user's account information.

**url parameters**

name | notes
----- | -----
id | the id of the user

**query parameters**

none

**example**

*request*
```
GET /users/1
```

*response*
```
{
  "data": {
    "id": 1,
    "username": "bob",
    "email": "bob@example.com"
  }
}
```

#### `GET /users/:id/products`

Gets a specific user's product listings.

## Products

Products are the items that users post to create raffles.

### `GET /products`

**url parameters**

none

**query parameters**

name | notes
----- | -----
skip | the amount of records to "skip"
take | the amount of records to rerturn

**example**

*request*
```
GET /users/1
```

*response*
```
{
  "data": {
    "id": 1,
    "username": "bob",
    "email": "bob@example.com"
  }
}
```

### `GET /products/:id`

Gets information about a single product.

**url parameters**

name | notes
----- | -----
id | the id of the product

**query parameters**

name | notes
----- | -----
token | ....


## Tickets


#### `POST /tickets`

Creates a new ticket for a given product raffle.

**body parameters**

name | required | notes
----- | ----- | -----
raffle_id | yes | this is the raffle id

**example**

*request*

```
POST /tickets

{
  "raffle_id": "2166"
}
```

*response*

```
HTTP/1.1 200 OK

{ 
  "data": {
    "id": 123
  }
}
```

#### `DELETE/ticket/:id`

...