### I. Branch creation, repository cloning & first launch of the React app
1. Create new branch based on the branch `main`
2. Open VS Code and clone repository with `git clone https://github.com/Lichtwerkstatt/XRTL_SPA.git`
3. Select new branch under Source Control -> ... -> Checkout to...
4. First redirect to the client folder in the console with `cd .\client\`
5. Then install the dependencies of the web application with `npm install`
6. The React App can be started after that with `npm start` (If Node.js version > 16 is installed, then App can be started with `npm run start_18`)

***

### II. Local server start
* More information about Nodemailer 

1. Open a new terminal in VS Code and redirect the server folder with `cd .\server\`
2. Install all dependencies with `npm install` 
3. Customise the `.env` file <br>
* A sample file for the `.env` file can be found under `server/.env.template`.<br>
* Copy the content of this file into a newly created file that only has the `.env` extension. (If the file is not visible, simply enable it in the menu bar under Display --> Show Hidden Info)<br>
* Adapt the following lines:<br>
a. **Line 4:** Instead of "#Component", insert the corresponding authentication key that is stored on the microcontrollers (ESP32s).<br>
b. **Line 9-11:** Set the PASSWORD, the EMAILUSER and the HOST from your email address. <br>
c. **Line 14-15:** Then set the email address as EMITTER and the RECEIVER (if more than one, separate with a comma).<br>
d. (optional) **Line 16-20:** Customise the subject and the content of the email according to your preferences<br>
4. Start the server with node `server.js` or `serverWithACcessCode.js`
* The former is used if no AccessCode is required to establish a connection to the server
* The second should be started if an access code is to be entered during the login process, whereupon a connection to the server can be established if the authentication with the server was successful.
* In addition, the access codes are sent by email to the recipients defined within the `.env` file

***
