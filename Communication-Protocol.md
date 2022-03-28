The protocol is defined in the socket definition in /server/server.js

### general protocol
Detailed information about the underlying protocol may be needed for ESP implementation and can be found [here](https://github.com/socketio/socket.io-protocol). Short Summary:
* Packages are sent in a websocket frame
* Websocket frame is always of type "message" (exception: binary attachments)
* First character encodes the engine.io package type
* Second character encodes the socket.io package type
* Optional next character encodes the number of attachments
* Attachments are sent in a separate, following frame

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
  "controlId": "top", <- Control Element of Component (top/bottom for KM100)
  "command" : { 
    "steps" : 100, <- number of steps to turn
    }
}
```
```json
{
  "userId" : "user1234",
  "componentId": "KM100_1",
  "command" : "stop" <- aborts all rotations in progress
}
```
* Slider Control
```json
{
  "userId" : "user1234",
  "componentId" : "iris",
  "command" : { "position" : 50 } <- slider Position
}
```
* Laser
```json
{
  "userID" : "user1234",
  "componentId" : "laser_1",
  "command" : { "laser" : true } <- true: laser on; false: laser off
}
```
* ESP32Cam
```json
{
  "userId" : "user1234",
  "componentId" : "ESP32Cam_1",
  "command" : "startStreaming"
}
```
```json
{
  "userId" : "user1234",
  "componentId" : "ESP32Cam_1",
  "command" : "stopStreaming"
}
```
```json
{
  "userId" : "user1234",
  "componentId" : "ESP32Cam_1",
  "controlId" : "pan",
  "command" : { "position" : 180 }
}
```
```json
{
  "userId" : "user1234",
  "componentId" : "ESP32Cam_1",
  "controlId" : "tilt",
  "command" : { "position" : 0 }
}
```
* Every Component
  * `getStatus` (userId, component)
```json
{
  "userId" : "user1234",
  "componentId" : "KM100_1",
  "command" : "getStatus"
}
```
  * `restart` (userId, component)
```json
{
  "userId" : "user1234",
  "componentId" : "KM100_1",
  "command" : "restart" <- save current state and restart ESP
}
```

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

### pic
used to transmit images from components (cam) to server or from server to client
```json
{
  "componentId":"ESP32Cam_1",
  "image":{"type":"Buffer","data":<binary image data>} <- image encoded as jpeg, uint8
}
```

### experiment
used for first implementation test,
maybe deprecated

### error messages
error emitted by components to signal unexpected behaviours
```
0: deserialization failed  <- unable to parse message
1: field is null           <- could not find mandatory field or variable is _very_ poorly named
2: wrong type              <- field is of wrong type
3: value out of bounds     <- target value is not supported
4: unknown command         <- controlId unknown or not supported by the component
5: component disconnected  <- unable to reach target component
6: component busy          <- component is busy [up for discussion: code should be non blocking, new input is possible -- e.g. for stop commands]
```