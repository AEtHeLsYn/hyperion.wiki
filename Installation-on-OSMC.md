Install Hyperion on OSMC
First we need to install some packages

sudo apt-get update && apt-get upgrade && apt-get install git libqtcore4 libqtgui4 libqt4-network libusb-1.0-0 libprotobuf9 ca-certificates

Download Hyperion:
wget -N https://raw.github.com/tvdzwan/hyperion/master/bin/install_hyperion.sh

This may fail when your systemtime is not correct! check time with:
date

Now install hyperion
sh ./install_hyperion.sh
put config in /etc

Enable GPIO's:
vi /boot/config.txt
add the next line
dtparam=spi=on

Now we need killall for some scripts im using
apt-get install psmisc

Now everytime it will run as root user when we boot, we dont want that otherwise we cannot use our colourswitch and on/off button
So we remove the hyperion symoblic link at /etc/init.d

Next we create hyperion.service file and put that in /etc/systemd/system (this wil open hyperion as OSMC user every boot)
[Unit]
Description=Hyperion
 
[Service]
Type=simple
User=osmc
Group=osmc
UMask=007
ExecStart=/opt/hyperion/bin/hyperiond /etc/hyperion.config.json
ExecReload=/bin/kill -HUP $MAINPID
Restart=on-failure
TimeoutStopSec=10
 
[Install]
WantedBy=multi-user.target

After that we copy the colourswitch.py, off.py and switch.py to /home/osmc/hyperion

Last we define the button in remote.xml 
<yellow>RunScript("/home/osmc/hyperion/colourswitch.py")</yellow>
<blue>RunScript("/home/osmc/hyperion/switch.py")</blue>
<red>RunScript("/home/osmc/hyperion/off.py")</red>
and put remote.xml on /home/osmc/.kodi/userdate/keymaps

Done!