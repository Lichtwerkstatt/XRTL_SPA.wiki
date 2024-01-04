### I. Branch Creation, Repository Cloning & First Launch of the React App
1. Create new branch based on the branch `main`
2. Open VS Code and clone repository with `git clone https://github.com/Lichtwerkstatt/XRTL_SPA.git`
3. Select new branch under Source Control -> ... -> Checkout to...
4. First redirect to the client folder in the console with `cd .\client\`
5. Then install the dependencies of the web application with `npm install`
6. The React App can be started after that with `npm start` (If Node.js version > 16 is installed, then App can be started with `npm run start_18`)

***

### II. Local Server Start
* More information about (Nodemailer)[https://nodemailer.com/about/]

1. Open a new terminal in VS Code and redirect the server folder with `cd .\server\`
2. Install all dependencies with `npm install` 
3. Customise the `.env` file 
* A sample file for the `.env` file can be found under `server/.env.template`.
* Copy the content of this file into a newly created file that only has the `.env` extension. (If the file is not visible, simply enable it in the menu bar under Display --> Show Hidden Info)
* Adapt the following lines:
a. **Line 4:** Instead of "#Component", insert the corresponding authentication key that is stored on the microcontrollers (ESP32s).<br>
b. **Line 9-11:** Set the PASSWORD, the EMAILUSER and the HOST from your email address. <br>
c. **Line 14-15:** Then set the email address as EMITTER and the RECEIVER (if more than one, separate with a comma).<br>
d. (optional) **Line 16-20:** Customise the subject and the content of the email according to your preferences<br>
4. Start the server with node `server.js` or `serverWithACcessCode.js`
* The former is used if no AccessCode is required to establish a connection to the server
* The second should be started if an access code is to be entered during the login process, whereupon a connection to the server can be established if the authentication with the server was successful.
* In addition, the access codes are sent by email to the recipients defined within the `.env` file

***
### III. Adaptation of the experiment file
1. Create a new folder with the name of the experiment within the experiment folder under `client/src/components/experiment/`
2. A new file with the name of the experiment and the extension `.js` should then be created within this new folder 
3. Insert the following code:
```javascript
/**
 * Experiment Setup Component
 *
 * @description Within this React component, all experiment components are intialised and the renderings of their windows, if selected, are handled.
 * In addition, important variables are passed to the individual components.
 *
 * @param {Set} selected - Set contains the controlIds of the component windows that are currently opened/rendered
 * 
 * @example 
          {props.selected.has(// general controlId) && ( // handles the renderings of the window, if the variable selected includes the controlId 
          <COMPONENT  
          title= // Title within the topper of the component window
          id={// general controlId of the component}
          controlIdTop={// controlId for the upper stepper motor}
          controlIdBottom={// controlId for the lower stepper motor}
          top={// Positioning at the height of the window}
          left={// Positioning at the width of the window}
        />
        )}
 *
 * @returns {React.ReactElement} Experiment setup component
 */

const YourExperiment = (props) => {
    return (
        <div>
        </div>
    );
};
export default YourExperiment;
```
4. Creation of the components occurring within the experiment in the experiment file 
* If a completely new component is to be created, follow the instructions under [here](https://github.com/Lichtwerkstatt/XRTL_SPA/wiki/Add-New-Component-Window) from **step I**.
* If a component with a window already exists within the assembly folder under `client/src/components/assembly`, then follow the instructions under [here](https://github.com/Lichtwerkstatt/XRTL_SPA/wiki/Add-New-Component-Window) from **step II**.
5. After all components within the experiment file have been initialised, the 3D model of the experiment must be inserted within the folder under `client/src/components/experiment/YourExperiment`
* More information can be found in this [article](https://github.com/Lichtwerkstatt/XRTL_SPA/wiki/Integration-Virtual-3D-Setup)

***

### IV. Linking the New Experiment File and 3D Model
1. Open the file `client/src/components/UI/experimentUI/VirtualLayer.js` and update the path of the 3D model (line 1) 
2. In **client/src/components/UI/experimentUI/ExperimentUILayer.js** update the path to the experiment file (line 1) 

***
### V. Further Adjustments
#### Login Window
* Within the folder `client/src/components/Login` there are two files (`Login.js` & `LoginWithAccessCode.js`)
* To change the window to the one with AccessCode go to `client/src/App.js` and import in line 8 instead of `./components/Login/Login` `./components/Login/LoginWithAccessCode`

***

#### Changing the Connection of the Local Running Server
* After the desired login window has been selected, the server address to which the client is to establish a connection can now be adjusted. By default, `http://localhost:3000` is selected, under which the server can be found when it has been started as described in II.
* In line 21 of the `client/src/components/Login/Login.j`s or `client/src/components/Login/LoginWithAccessCode.js` file, further addresses can be added or the localhost one can be replaced 
* If further addresses are added, the 0 in `setConnection(connectionOption[0].title)` in line 43 must be replaced accordingly

***

#### Remove Welcome Window
* Remove line 70 in `client/src/components/UI/experimentUI/ExperimentUILayer.js`

***

#### Edit Manual Window 
* Manual can be edited under `client/src/components/experiment/ComponentDescription/ManualWindowContent.js`
* If new paragraphs have been added, the length must be adjusted within the `<Stepper />`
