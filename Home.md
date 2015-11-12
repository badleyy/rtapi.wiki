RTAPI is the server-side REST api of the raft raffle platform.


## Responses

RTAPI uses a standardized response data structure:

```
{
  "response": { ... TODO ... }
}
```

## Requests

The majority of requests made against the api should use `ContentType: application/json`.