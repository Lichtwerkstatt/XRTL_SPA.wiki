# Client
```
src
├─ components
│  ├─ assembly <- Component windows (Set the window properties and fill it with the corresponding control elements from the CtrlUnits folder)
│  ├─ Chat <- Contains the chat component and the associated CSS file
│  ├─ Console <- Contains the console component and the associated CSS file
│  ├─ experiment 
│  │  ├─ ExperimentName <- Experiment component initialisation + mesh file (3D visualisation of the expeirment)
│  │  └─ ComponentDescription <- Description texts of the optical components & experiment-specific texts
│  ├─ Login <- Contains the login component and the associated CSS file
│  └─ UI <- UI Elements
│     ├─ CSS <- Cascading Style Sheets of the control elements, navigation bar and windows
│     ├─ CtrlUnits <- Control classes with control elements consisting of the templates
│     ├─ experimentUI <- Important parts of the app (navigation bar, VirtualLayer, Window, etc.)
│     ├─ templates <- Control element templates
│     └─ windows <- Some other windows (e.g. Information, OverviewCam)
└─ services <- App wide service definitions
App.js <- Includes all the React components
index.js <- Entry point of App   
```

# Server
```
server.js <- entry point server side application
```