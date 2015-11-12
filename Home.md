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

## Requests

The majority of requests made against the api should use `ContentType: application/json`.