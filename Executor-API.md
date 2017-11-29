# Resources

## 1. Session

### POST

```HTTP
POST /session

{
    "computationGraph" : {},
    "deadline" : "{DateTime}",
    "budget" : 0.0
}
```

Execution can be refused, for example - because of impossible constraints. If not, method returns Id of created session:

```JS
{
    "sessionId": "nguid"
}
```

For budget it's recommended to use [decimal](https://docs.microsoft.com/en-us/dotnet/articles/csharp/language-reference/keywords/decimal) type or equivalent.

Computation graph structure is described in [Entities](https://github.com/alex-ks/Filomena/wiki/Entities) wiki page.

### PUT

```HTTP
PUT /session/{sessionId}

{
    "deadline" : "{DateTime}",
    "budget" : 0.0
}
```
(All parameters of post except computation graph)

### GET

```HTTP
GET /session/{sessionId}
```

Response (Graph diff):
```JS
{
    "operations" : [
        { "id": 0, "status": "smth" } // Awaits/Running/Completed/Abourted/Failed
    ],
    "mnemonicsTable" : {
        "A" : "..." // Value
    }
}
```

### DELETE

```HTTP
DELETE /session/{sessionId}
```

Responce: OK/NotOK.

## 2. Session.Operation

### POST

Not implemented.

### PUT

Should be used to set a status or result of operation which is not handled by the executor.

```HTTP
PUT /session/{sessionId}/operation/{operationId}

{
    "status": "...",
    "result": "..."
}
```

Result is a tuple of all operation's outputs' values. Tuple's members use mnemonics table values' syntax.
Status or result may be omitted.

### GET

```HTTP
GET /session/{sessionId}/operation/{operationId}
```

Response:
```JS
{
    "status": "...",
    "result": "..."
}
```

Result is present only if operation execution is successfully completed. Result uses the same rules as PUT.

### DELETE 

Not implemented.