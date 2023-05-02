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
used for control of experimental components, mostly Client to Component.
Every command holds the unique controlId of the module it is directed at followed by the command itself which can hold several key value pairs. Each key controls a specific function of the module and the control keys a module can interprete depend on the module type. A list of available module types and their respective control keys can be found in the [XRTL Hardware wiki](https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/home).
```json
{
  "controlId":"km100_bottom", <- specifies motor
  "command": {
    "moveTo": 3300,           <- move to absolute step position 3300
    "hold": true,             <- keep motor powered after movement
  }
}
```

### status
used for status feedback, response on `getStatus`, is send by default before and after every actuation based on `command`
```json
{
  "controlId": "km100_top", <- Component Identifier
  "status" : { 
    "busy" : true or false <- status if component is doing stuff right now, disables UI element to prevent overloading
    "absolute" : 350,      <- motor position on absolute scale (e.g. steps for stepper)
    "relative" : 90        <- motor position on relative scale (as percentage of overall range)
    }
}
```

### message
used for first implementation test, 
will be later used for inter-user chat
Payload
```json
{
  "userId": "beetlebum", <- username
  "message": "Hello World!", <- message
  "color": "#bf9000", <- color of the username

}
```

### data
used to transmit data (like images) from components (for example cam) to server or from server to client
```json
{
  "componentId":"ESP32Cam_1",
  "type": "image",
  "dataId": ...,
  "data": {
     "type": "Buffer", 
     "data": [...] <- image encoded as jpeg, uint8
     }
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
4: unknown key             <- key in a mandatory field could not be interpreted
5: component disconnected  <- unable to reach target component
6: component busy          <- component has not yet finished handling the last command
                              [will still respond to some commands like stop, reset or getStatus]
```