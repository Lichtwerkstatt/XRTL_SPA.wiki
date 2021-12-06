The protocol is defined in the socket definition in /server/server.js

### connection /disconnect
default messages by SocketIO, used by library
* Server holds Id
* emits message when user joined
* emits message when user disconnected

### command
used for control of experimental components, mostly Client to Component
* Rotary Control
```json
{
  "userId" : "user1234", <- Id of user, who initiated command
  "componentId": "km100_1", <- Component Identifier
  "controlId": "top", <- Control Element of Component (top/down for KM100)
  "command" : { 
    "steps" : 100, <- number of steps to turn
    }
}
```
* Every Component
  * `getStatus` (userId, component)

### status
used for status feedback, response on `getStatus`, is send by default before and after every actuation based on `command`
```json
{
  "componentId": "km100_1", <- Component Identifier
  "status" : { 
    "busy" : true or false <- status if component is doing stuff right now, disables UI element to prevent overloading
    "top" : rotation status of top control
    "bottom" : rotation status of bottom control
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
