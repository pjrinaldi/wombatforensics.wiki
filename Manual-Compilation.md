So until I get a release finished, here are instructions to get Wombat Forensics compiled on your own. This has been tested to work on Ubuntu and Elementary OS.

First off, you need Qt5.11.x installed. You also need to have the Qt bin file in your $PATH so it will work.

1. Install and Configure Qt5.11.2 (I use the Qt Installer rather than package management)
2. Install the additional packages (and their dependencies) through apt: mesa-common-dev, libtsk-dev, libewf-dev,
   libpulse-dev, libglu1-mesa-dev
3. Create a directory in /usr/local/lib/ named "outsidein".
4. Add the /usr/local/lib/outsidein path to a file called outsidein.conf in /etc/ld.so.conf.d/
5. Run ldconfig as root.
6. cp the wombatprep script to /usr/local/bin/
7. cp the wombatprep.service file to /etc/systemd/system/
8. enable wombatprep service: sudo systemctl enable wombatprep.service
9. start wombatprep service: sudo systemctl start wombatprep.service
10. run "make", if it fails, run: "qmake wombatforensics.pro"
11. run "make" and you should end up with a wombatforensics executable in the main directory.

Notes: Currently, only a debug version compiles since I haven't done any releases yet, so the file should be bigger than the released version. Use the software and report any software bugs/feature requests back to me so I can work on them.