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
rum `sudo apt-get update` and `sudo apt-get upgrade` to keep your system up to date.
