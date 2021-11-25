# Goals
* building a customizable Framework for Remote Access of experimental setups
* based on open web technologies, focused on UI and XR Integration
* users : schools, students, research
* access via Web Browser
* support of simultaneous access -> group works
* access modes
  * local: access via Wifi Router in Lab
  * organizational: login with LDAP authentification
  * open: access from everywhere via VM

## Milestones

### Milestone 1 (End 2021)
* building functional demonstrator of data flow from UI to experiment component
* using SocketIO / Websockets
* React Components for UI, general components, experiment specific

### Milestone 2 (Feb 2022)
* implementation of Michelson Interferometer based on [Thorlabs Kit](https://www.thorlabs.com/newgrouppage9.cfm?objectgroup_id=10107&pn=EDU-MINT2/M)
* control linear stage, kinematic mirror, light source
* video/picture stream of screen
* optional extension to determination of refraction index

### Milestone 3 (Summer 2022)
* implementation of Quantum Experiment (Single QBit Computer)
* UC2 Experiment?
* full XR support
* VideoChat via WebRTC
* state management


## Setup
* user accesses experiment via URL (JavaScript Bundle) 
  * VM runs nodeJS in docker container
  * open ports for HTTP/SocketIO
* interactive virtual experiment on 3D canvas ([React Three Fiber](https://docs.pmnd.rs/react-three-fiber/getting-started/introduction) and [Drei](https://docs.pmnd.rs/drei/introduction))
* interaction opens component specific react modals with control elements
  * components have hardware controlled and software controlled limits/restrictions
* changes get communicated to "real" component and updated in own and other users ui
* experiment returns to home state (timeout, shutoff)

