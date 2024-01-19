## Requirements:
* Computer for setting up the Raspberry Pi operating system
* Computer with SD card reader or hub, which has one 
* A screen, keyboard and mouse OR a Raspberry Pi 7" LCD touchscreen and keyboard with mouse 

# Installation of Operating System
1. Install Raspberry Pi Imager ([https://www.raspberrypi.com/software/](https://www.raspberrypi.com/software/)) on computer with SD card reader or a computer with a hub that can read SD cards.
2. Insert the SD card from or for the Raspberry Pi into the card reader.
3. Start the installed software "Raspberry Pi Imager" on your computer.
4. Select "Raspberrry PI OS (32 bit)" under "CHOOSE OS" within the programme.
5. Choose the appropriate SD card under "CHOOSE STORAGE" if it is not already selected.
6. Then click on "WRITE". When finished, remove the SD card and insert it into the Raspberry Pi.

***

# Updating the Operating System
* Once the Raspberry Pi has been freshly installed, the operating system and distributions should be updated. <br>
The commands and their benefits are listed below.
1. Update the package list <br>
`sudo apt update`
2. Upgrade to the latest packages <br>
`sudo apt upgrade`
3.  Perform a distribution upgrade <br>
`sudo apt dist-upgrade`

***

# Libary Setup
1. Open a console and type in the following to download the latest Node.js und npm version:<br>
`sudo apt-get install node.js npm`

2. To check whether Node.js and npm have been installed correctly, enter the following: <br>
`node –version` <br>
`npm --version`

3. Afterwards, Git and Nginx must be installed with the following command: <br>
`sudo apt install git nginx`

4.  You can check whether Git and Nginx have been successfully installed with ... <br>
`git --version` <br>
`nginx -v`

5. Now you have all the tools you need to pull in a GitHub repository, install the dependencies and set up a reverse proxy.

***

# Clone GitHub Repository
1. Clone GitHub repository after Git has been successfully installed with the command: <br>
`git clone https://github.com/Lichtwerkstatt/XRTL_SPA.git`
2. Change the Folder with: `cd XRTL_SPA`
3. Change the branch within the repository with:
`git checkout NAME` <br>
If the name of the branch is not known, all branch names can be displayed with `git branch -a`

***

# Installing the Dependencies of the Server
(1. Navigate with `cd` to the working directory where the folder XRTL is located.)
2. Then navigate with `cd server` into the folder of the server.
3. After that install or update the dependencies with `npm install`

***

# Customisation of the Bash Script
1. Navigate with `cd` to the working directory where the folder XRTL is located. (/home/xrtl/XRTL_SPA)
2. Open the file `start_server.sh` to customise it.
3. Apdate in line 4 and 15 the corresponding file paths. (/home/xrtl/XRTL_SPA/server AND /home/xrtl/XRTL_SPA/client/build/.)
4. Save the file and close the editor. 
5. Move this file to the home directory of the Raspberry Pi so that when you change it, it does not cause a conflict when the repository is pulled and the server can be started more quickly.

***
# Create a Reverse Proxy to host the Web Application
* To access the React app via the Raspberry Pi's IP address, you will need to set up a reverse proxy using Nginx. This should already be installed as described in the Library Setup section. 

1. Enable Nginx so that it automatically starts if the server restarts. <br>
`sudo systemctl enable nginx`
2. Open the file `default` under the following file path: <br>
`sudo nano /etc/nginx/sites-available/default`
3. In this file, write behind `server_name_` the IP of your Raspberry Pi.
4. Save the file (Ctrl+C) and exit (Ctrl+X).
5. Restart the webserver <br>
`sudo service nginx restart`
6. Test if everthing is working probatly with the command 
`systemctl status nginx`

***
# .env File Customisation
* More information about [Nodemailer](https://nodemailer.com/about/)
1. A sample file for the `.env` file can be found under `server/.env.template`.
2. Copy the content of this file into a newly created file that only has the .env extension. (If the file is not visible, simply enable it in the menu bar under Display --> Show Hidden Info)
3. Adapt the following lines:
* **Line 4**: Instead of "#Component", insert the corresponding authentication key that is stored on the Raspberrys.
* **Line 9-11**: Set the PASSWORD, the EMAILUSER and the HOST from your email address.
* **Line 14-15**: Then set the email address as EMITTER and the RECEIVER (if more than one, separate with a comma).
* (optional) Line 16-20: Customise the subject and the content of the email according to your preferences

***

# Starting the Sever
* Open a console and enter: <br>
`bash start_server.sh` <br>
The file must be located in the home directory!

