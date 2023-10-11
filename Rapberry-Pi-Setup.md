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

***

# Clone GitHub Repository
1. Clone GitHub repository after Git has been successfully installed with the command: <br>
`git clone https://github.com/Lichtwerkstatt/XRTL_SPA.git`
2. Change the branch within the repository with:
`git checkout NAME` <br>
If the name of the branch is not known, all branch names can be displayed with `git branch`
