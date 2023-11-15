* This article describes the creation and integration of a 2D VirtualLayer that uses an image or image stream as the background of the Recat app.
* Hitboxes are placed on the background and clicking on them opens the corresponding component window. 
* This requires the react-img-mapper library, which needs an image as a source on which the hitboxes are placed.
* If there is no server connection, the hitboxes are projected onto the imported image of the experiment.
* If there is a server connection, an image with a transparent background (can be downloaded [here](https://github.com/Lichtwerkstatt/XRTL_SPA/blob/MichelsonSimple/client/src/components/experiment/2D%20Model/media/Transparent.png)) is used as the source for react-img-mapper, as the image stream of the ESP32 cam cannot be used as a source. Instead, the ESP32 cam stream is placed behind the transparent image with the hitboxes and can be viewed in full.
***
## Folder Structure after Integration of the 2D VirtualLayer with Hitboxes
```
src
├─ components
│  ├─ experiment 
│  │  ├─ 2DExperimentName 
|  |  |   ├─ CSS
|  |  |   |   └─ StylesFile.css
|  |  |   ├─ media
|  |  |   |   ├─ ImageOfTheExperimentFromAbove.png
|  |  |   |   └─ Transparent.png
|  |  |   └─ 2DModelWithHitboxes.js
|  |  ├─ ExperimentName <- Experiment component initialisation + mesh file (3D visualisation of the expeirment)
│  │  └─ ComponentDescription <- Description texts of the optical components & experiment-specific texts
```
***

## Creation of Necessary Folders & Installation of Required Library
1. Install the [react-img-mapper](https://github.com/img-mapper/react-img-mapper) library into the client directory via the console with <br>
`npm install react-img-mapper --save`. 
2. Create a new subdirectory under `/src/components/experiment` that will contain all the files for the 2D VirtualLayer with hitboxes.
3. In the newly created folder, create two more folders named `media` and `CSS`.
4. Insert the following into the `media` folder:<br>
     a. Image of the experiment from above (in jgp or png format)<br>
     b. And if required a transparent image (see [here](https://github.com/Lichtwerkstatt/XRTL_SPA/blob/MichelsonSimple/client/src/components/experiment/2D%20Model/media/Transparent.png))
5. Create a new file in the `CSS` folder and insert the following code: 
```
.presenter {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
}

.tooltip {
    position: absolute;
    color: #fff;
    padding: 10px;
    background: rgba(1, 189, 125, 0.8);
    border-radius: 5px;
    pointer-events: none;
    z-index: 9999;
}
```

***
## What to do in the Newly Created 2D VirtualLayer File
* If in doubt, you can find an example [here](https://github.com/Lichtwerkstatt/XRTL_SPA/blob/MichelsonSimple/client/src/components/experiment/2D%20Model/2D_MI_Overlay.js).
* The website of the react-img-mapper library can be found at this [link](https://github.com/img-mapper/react-img-mapper)
* Paste the following code into the file and modify it as appropriate (line 2, 3, 6 and 30):
```
import ESPCam from "../../UI/templates/ESPCam";
import OfflineModel from "./media/ImageOfTheExperimentFromAbove"; // Change filename
import Model from "./media/Transparent.png"; // Change filename if necessary
import ImageMapper from "react-img-mapper";
import React, { useState } from "react";
import "./CSS/2D_Overlay.css"; // Change filename if necessary
/**
 * OverviewCam Stream as a 2D-VirtualLayer
 * 
 * @description Within this React component, the OverviewCam stream is set as the background of the React app, and hitboxes are placed where the optical components are. 
 * Clicking on these boxes will open the corresponding component window. If there is no connection to the server, an image is used instead of the stream.
 * 
 * @param {Function} toggleSelect - Adds the clicked component to the set in AppContext
 * @param {Set} selected - Contains the components whose component windows are currently open.
 * @param {Socket} socket - Holds the connection to the server
 * 
 * @returns {React.ReactElement} 2D VirtualLayer
 */

const Overlay = (props) => {
    const [hoveredArea, setHoveredArea] = useState(null);

    // Definition of all hitboxes by specifying the controlId, the shape, the coordinates (x_start, y_start, x_end, y_end) 
    // and the text to be displayed when hovering over the box.
    let MAP = {
        name: "MI_Simple_imagemap",
        areas: [
             // Define here all hitboxes in form of the example giving below
            // the controlIds have to match be the one used within the client/src/components/experiment/YourExperiment / YourExperiment.js
            { controlId: "CONTROLID", shape: "rect", coords: [380, 0, 1100, 100], desc: 'DECRIPTION' },
        ]
    };

    // Returns the position where the text to be displayed is to be placed
    const getTipPosition = (area) => {
        return { top: `${area.center[1]}px`, left: `${area.center[0] - 20}px` };
    }

    // Adds the clicked component to the set within the AppContext, whereupon the corresponding component window is rendered.
    const clicked = (area) => {
        props.toggleSelect(area.controlId);
        // console.log('You clicked on ' + area.controlId + ' !');
    }

    // Displays the hitbox and the description when hovering over the box with the mouse
    const enterArea = (area) => {
        setHoveredArea(area);
        //console.log("Going in...");
    }

    // Ensures that the hitbox and the description are no longer displayed when you leave the box area with the mouse
    const leaveArea = (area) => {
        setHoveredArea(null);
        //console.log("Going out...");
    }

    return (
        <div className="grid">
            <div className="presenter">
                <div style={{ position: 'relative', zIndex: 0 }}>

                    {/* ESPCam Stream can only be displayed if there is a connection to the server. Otherwise, the OfflineModel image is used as the basis for the hitboxes (see src of the ImageMapper) */}
                    {props.socket.connected ?
                        <ESPCam component={'overview'} width={String(window.innerWidth)} height={String(window.innerHeight)}
                            style={{ top: '0px', transform: 'rotate(180deg)', height: '100%', width: '100%', margin: '0', display: 'block' }} />
                        :
                        <div />
                    }

                    {/* To render the hitboxes, the ImageMapper requires an image as a source (in this case a transparent image if there is a server connection 
                        and a replacement image if not) and the already defined boxes, which are then projected onto the image. */}
                    <ImageMapper
                        src={props.socket.connected ? Model : OfflineModel}
                        map={MAP}
                        onClick={(area) => clicked(area)}
                        onMouseEnter={(area) => enterArea(area)}
                        onMouseLeave={(area) => leaveArea(area)}
                        lineWidth={2}
                        strokeColor={"white"}

                        width={window.innerWidth}
                        height={window.innerHeight}
                    />
                    {/* Handles displaying the description when hovering over the box with the mouse */}
                    {hoveredArea && (
                        <span className="tooltip"
                            style={{ ...getTipPosition(hoveredArea) }}>
                            {hoveredArea && hoveredArea.desc}
                        </span>
                    )}
                </div>
            </div>
        </div>
    )
}
export default Overlay;
```

***
## What to do in the VirtualLay.js File
* file can be found under the following path: `client/src/components/UI/experimentUI/VirtualLayer.js`
* If in doubt, you can find an example [here](https://github.com/Lichtwerkstatt/XRTL_SPA/blob/MichelsonSimple/client/src/components/UI/experimentUI/VirtualLayer.js).
* Import the newly created 2D-VirtualLayer file within the `VirtualLayer.js` file with 'import Model2d from "../../experiment/2D Model/2D_VirtualLayer";'.
* Insert the following code within the else statement:
```
// To display the OverviewCam as a VirtualLayer
    return (
      <Model2d
        toggleSelect={appCtx.toggleSelectedComp}
        selected={appCtx.selectedComps}
        socket={socketCtx.socket}
      />
    );
```
