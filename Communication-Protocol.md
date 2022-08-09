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
In general there are two type of commands: simple commands that apply to the component as a whole and complex commands that control a specific function. For a complex command the controlId as well as the intended value need to be provided. The admissible type and range of values depent on the controlId and will be evaluated by the component. For example the controlId for a relais accepts a boolean while a stepper motor would accept an integer in a specific range that might differ from the range of other steppers.
* Rotary Control (stepper)
```json
{
  "userId" : "user1234", <- Id of user, who initiated command
  "componentId": "km100_1", <- Component Identifier
  "command" : { 
    "controlId": "top", <- Control Element of Component (top/bottom for KM100)
    "val" : 100 <- number of steps to turn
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
* Rotary control (servo)
```json
{
  "userId" : "user1234",
  "componentId" : "ESP32Cam_1",
  "command" : {
    "controlId" : "tilt",
    "val" : -30 <- target value of servo
  }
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
* Laser (power supply controlled via relais)
```json
{
  "userID" : "user1234",
  "componentId" : "laser_1",
  "command" : {
    "controlId" : "greenLaser",
    "val" : true <- true: laser on; false: laser off
  } 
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
  "command" : {
    "controlId" : "gray",
    "val" : true <- enables or disables gray filter
  }
}
```
```json
{
  "userId" : "user1234",
  "componentId" : "ESP32Cam_1",
  "command" : {
    "controlId" : "frame size",
    "val" : "XGA" <- available formats: UXGA(1600x1200), SXGA(1280x1024), XGA(1024x768), SVGA(800x600), VGA(640x480), QVGA(320x240), CIF(352x288)
  }
}
```
```json
{
  "userId" : "user1234",
  "componentId" : "ESP32Cam_1",
  "command" : {
    "controlId" : "frame rate",
    "val" : 15 <- cap frames per second, might drop lower depending on frame size and connection in reality
  }
}
```
```json
{
  "userId" : "user1234",
  "componentId" : "ESP32Cam_1",
  "command" : {
    "controlId" : "contrast",
    "val" : -2 <- range: (-2,2)
  }
}
```
```json
{
  "userId" : "user1234",
  "componentId" : "ESP32Cam_1",
  "command" : {
    "controlId" : "brightness",
    "val" : -2 <- range: (-2,2)
  }
}
```
```json
{
  "userId" : "user1234",
  "componentId" : "ESP32Cam_1",
  "command" : {
    "controlId" : "window", <- choose a specific window in highest resolution (1600x1200), overwritten bei frame size
    "xOffset" : 300,        <- offset: origin of window
    "yOffset" : 200,
    "xLength" : 800,        <- length: size of window. Aspect ratio (4:3) needs to be conserved
    "yLength" : 600  
  }
}
```
digital pan, tilt and zoom:
```json
{
  "userId" : "user1234",
  "componentId" : "ESP32_cam",
  "command" : {
    "controlId" : "digital zoom",
    "val" : -1  <- decrease zoom stage
  }
}
```
```json
{
  "userId" : "user1234",
  "componentId" : "ESP32_cam",
  "command" : {
    "controlId" : "digital pan",
    "val" : 1  <- pan to the right
  }
}
```
```json
{
  "userId" : "user1234",
  "componentId" : "ESP32_cam",
  "command" : {
    "controlId" : "digital tilt",
    "val" : 1 <- tilt upwards
  }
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
  * `reset` (userId, component)
```json
{
  "userId" : "user1234",
  "componentId" : "KM100_1" OR '*',  wildcard that every component responds to -- use with caution
  "command" : "reset" <- save current state and restart ESP
}
```
  * `init` (userId, component)
```json
{
  "userId" : "user1234",
  "componentId" : "KM100_1" OR '*',
  "command" : "init" <- takes current state and set it as the new starting point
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
6: component busy          <- component is busy driving a motor and will ignore new movement commands
                              [still answers to simple commands like stop and reset]
```