The [SwaggerSocket](http://github.com/wordnik/swagger-sockets) protocol is a JSON based protocol that runs preferably on top of the Websocket protocol, but can also be implemented using HTTP's long-polling Comet technique. The protocol workflow consists of:

    1. The client send an handshake request 
    2. If the server isn't accepting the handshake, an error message with be sent back to 
       the client with the reason explaining the handshake failure.
    3. If accepted, a success message will be returned containing a unique identity.
    4. After a successful handshake response, the client is allowed to send requests 
       by passing back it's identity augmented with N requests.

The server will asynchronously process all the requests and return response as soon as they are available. There is no guarantee the response will be returned in the same order as the requests were received. 

The connection between the client and the server can be, at any time, closed. In that scenario the client might re-handshake using the same 'identity', and resend its original requests list or a subset of it. The server may decides to reprocess all requests or get the available cached responses. The client is always guarantee to receive a response to its requests. The client may decides to drop its requests. In that case, the server must not cache previous responses and discard them automatically.

### SwaggerSocket Protocol Workflow
Initially, the client must send an handshake request. The client identity is represented by the 'identity' field. The identity field must be 0 and will be uniquely assigned by the server if the handshake succeed. The client must reuse that identity for all subsequent requests to the server. All requests will be rejected if the server cannot validate the identity of the client.

The client is allowed to handshake and invoke a resource root path at the same time during the handshake, but it is not allowed to receive any response's body. It is recommended to only attach a request if a resource needs some initialization logic.  If the handshake succeed, the request will be delivered to the resource which maps to the 'path' value, with the headers and query string.

```json
    {
        "handshake" : {
            "protocolVersion" : "1.0",
            "protocolName" : "SwaggerSocket",
            "dataFormat" : "JSON",
            "identity" : 0,
            "path" : "/any_url",
            "method" : "GET",
            "headers" : [
                {
                    "name" : "name",
                    "value" : "value"
                }
            ],
            "queryStrings" : [
                {
                    "name" : "name",
                    "value" : "value"
                }
            ],
        }
    }
```

If the server accepts the handshake,  message will be returned to the client using the unique identity value. The client must cache that identity for further re-use

```json
    {
        "identity" : "some_unique_uuid_generated_by_the_server",
        "status" : {
            "code" : "value",
            "reasonPhrase" : "reason"
        }
    }
```

If the server doesn't accepts the handshake, the following message will be returned (status code will be higher than 400)

```json
    {
        "identity" : "some_unique_uuid_generated_by_the_server",
        "status" : {
            "code" : "value",
            "reasonPhrase" : "reason"
        }
    }
```

On a successful handshake, the clientis now allowed to send requests using it's identity, augmented with an array of requests. Requests will be rooted/mapped to their associate resource using the 'path' field.

```json
    {
        "identity" : some_unique_uuid_generated_by_the_server,
        "requests" : [
            {
                "uuid" : 0,
                "method" : "POST",
                "path" : "/any_url/",
                "headers" : [
                    {
                        "name" : "Content-Type",
                        "value" : "test/plain"
                    }
                ],
                "queryStrings" : [
                    {
                        "name" : "foo2",
                        "value" : "bar2"
                    }
                ],
                "messageBody" : "Swagger Socket Protocol is cool"
            }
        ]
    }
```

The server will proceed the set of requests and may sent responses as they come, or wait for all responses to be available before sending back the final, aggregated set of responses, in the form of

```json
    {
        "identity" : some_unique_uuid_generated_by_the_server,
        "responses" : [
            {
                "uuid" : 0,
                "status" : "status",
                "path" : "path",
                "headers" : [
                    {
                        "name" : "name",
                        "value" : "value"
                    }
                ],
                "messageBody" : "messageBody"
            }
        ]
    }
```

If the server is unable to process the request(s), and error message must be sent back to cancel the current transaction

```json
    {
        "identity" : "some_unique_uuid_generated_by_the_server",
        "status" : {
            "code" : 500,
            "reasonPhrase" : "reason"
        }
    }
```

Individual response's status code could also be used to inform the client of a request failure

```json
    "responses" : [
        {
            "uuid" : some_unique_uuid_generated_by_the_server,
            "status" : 500,
            "path" : "path",
            "headers" : [
                {
                    "name" : "name",
                    "value" : "value"
                }
            ],
            "messageBody" : "messageBody"
        }
    ]
```

The client can sent multiple requests and correlate the response using the request/response identity value.