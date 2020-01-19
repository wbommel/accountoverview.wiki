## Installation

There are too many possibilities to install and run this solution, so I will stick to my prototype setup.
A Raspberry Pi using Raspbian lite.

### Official Help
[https://projects.raspberrypi.org/en/pathways/getting-started-with-raspberry-pi](https://projects.raspberrypi.org/en/pathways/getting-started-with-raspberry-pi) is a very good way to start with your Pi.

### Install Raspian 
* link to the official raspbian download page: [https://www.raspberrypi.org/downloads/noobs/](https://www.raspberrypi.org/downloads/noobs/)
* create file ssh ()

### Initial Setup
* logging in might fail due to initial english keyboard (user:pi / password:raspberry)
* run raspi-config
  - change password!
  
  - set hostname (optional)
  - WIFI setup (optional)

  - set locales

### Update System
run `sudo apt-get update` and `sudo apt-get upgrade` to keep your system up to date.

### Install MariaDB
- run `sudo apt-get install mariadb-server` which will install the latest version which is in the official raspbian repositores. When I was writing this guide the most up to date stable version was 10.4. The raspbian repository already had the 10.3.17 which was fine.
- run `sudo apt-get install phpmyadmin` to install the managment tool phpmyadmin. If you didn't install a webserver before (which I didn't), the install script will take care of that. I chose apache as webserver to be installed. After installation is done you will be prompted to enter an application password for phpmyadmin. Then you should be able to call the webinterface by `https://<your raspi ip>/phpmyadmin`. You can log in with user > phpmyadmin>  

