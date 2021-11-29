The protocol is defined in the socket definition in /server/server.js

### connection /disconnect
default messages by SocketIO, used by library

### control
used for control of experimental components
Payload:
* Rotary Control
```json
{
  "component": "km100_1", <- Component Identifier
  "control": "top", <- Control Element of Component (top/down for KM100)
  "command" : { 
    "steps" : 100, <- number of steps to turn
    "rotation": 180 <- current rotation status
    }
}
```

### message
used for first implementation test, 
will be later used for inter-user chat
Payload
```json
{
  "username": "beetlebum", <- username
  "message": "Hello World!", <- message
}
```

### experiment
used for first implementation test,
maybe deprecated
