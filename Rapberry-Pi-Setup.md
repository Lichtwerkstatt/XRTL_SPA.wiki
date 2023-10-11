# Installation of Operating System
1. Install Raspberry Pi Imager ([https://www.raspberrypi.com/software/](https://www.raspberrypi.com/software/)) on computer with SD card reader or hub with SD card reading capability.
2. Insert mini SD card of or for the Raspberry Pi into the card reader.
3. Start the Raspberry Pi Imager on your computer.
4. Select "Raspberrry PI OS (32 bit)" under "CHOOSE OS" within the programme.
5. Choose the appropriate SD card under "CHOOSE SD CARD" if it is not already selected.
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
1. Open a console and type in the following to download the latest Node.js version:<br>
`curl -sSL https://deb.nodesource.com/setup_18.x | sudo bash -`

2. To install Node.js, the following must be entered:<br>
`sudo apt install -y nodejs`

3. To check whether Node.js and npm have been installed correctly, enter the following commands in the console: <br>
`node –version` <br>
`npm --version`

4. Git must then be installed. To do this, the following command must be entered: <br>
`sudo apt updatesudo ` <br>
`apt install git`

5. Whether Git has been successfully installed can be checked with ... <br>
`git --version`

6. Finally, Nginx has to be installed with <br>
`sudo apt install nginx`
To check whether this was successful, enter 
`nginx -v`

***
# Create a Reverse Proxy to host the Web Application
* To access the React app via the Raspberry Pi's IP address, you will need to set up a reverse proxy using Nginx. This should already be installed as described in the Library Setup section. 

1. Enable Nginx so that it automatically starts if the server restarts. <br>
`sudo systemctl enable nginx`
2. Open the file `default` under the following file path: <br>
`sudo nano /etc/nginx/sites-available/default`
3. In this file, change what is after `server_name_` and put the IP of your Raspberry Pi instead
4. Save the file and exit.
5. Restart thze webserver <br>
`sudo service nginx restart`
6. Test if everthing is working probatly with the command 
`systemctl status nginx`

***

# Clone GitHub Repository
1. Clone GitHub repository after Git has been successfully installed with the command: <br>
`git clone https://github.com/Lichtwerkstatt/XRTL_SPA.git`
2. Change the branch within the repository with:
`git checkout NAME` <br>
If the name of the branch is not known, all branch names can be displayed with `git branch`

***

# Installing the Dependies of the XRTL React App and the Server
1. Navigate with `cd` to the working directory where the folder XRTL is located.
2. Then navigate with `cd .\client` to the folder of the React app.
3. After that install or update the dependencies with `npm install`
4. Then go back to the main folder with `cd ..`, and then change to the `server `folder with `cd .\server`
5. Repeat the installation or update of the dependencies there with `npm install`.

# Customisation of the Bash Script

