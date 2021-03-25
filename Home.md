# This project is meant to work on the SunFounder_PiCar-V sold on Amazon and various other places.
## The computer used in this project is a Raspberry Pi computer.
### The operating system installed is the debian/ubuntu distro (the default distro) from https://www.raspberrypi.org/software/
After installing the operating system onto the Raspberry Pi computer, the following configuration steps were used:

> git close https://github.com/sunfounder/SunFounder_PiCar-V.git
> cd SunFounder_PiCar-V/
> sudo ./install_dependencies
> cd SunFounder_PiCar
> picar servo-install

Apache web server was also installed onto the Raspberry Pi:
> sudo apt install php libapache2-mod-php -y

FSWebCam was installed onto the Raspberry Pi for the camera:
> sudo apt-get install fswebcam

Current directory structure of this project:

pi@raspberrypi:/var/www/html $ ls -l
total 8
-rw-r--r-- 1 pi pi   7 Mar 25 12:01 readme.txt
-rwxr-xr-x 1 pi pi 103 Mar 25 11:30 update.sh

See: https://github.com/Ardurover-robot/SunFounder_PiCar-V/blob/master/readme.txt