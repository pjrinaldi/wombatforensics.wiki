So until I get a release finished, here are instructions to get Wombat Forensics compiled on your own. This has been tested to work on Arch Linux with the BlackArch repo's enabled for easy forensic tool access.

First off, you need Qt5.12.x installed. You also need to have the Qt bin file in your $PATH so it will work.

1. Install and Configure Qt5.12.3 (I use the Qt Installer rather than package management so it doesn't get upgraded)
2. Install the additional packages (and their dependencies) through pacman: libewf, afflib, sleuthkit, libtar, gst-plugins-* for video, image filters for viewing images.
3. sudo cp tskextra/*.h to their respective directories in /usr/include/tsk/* fs->fs, vs->vs, base->base
4. run "make", if it fails, run: "qmake wombatforensics.pro"

That's it... you should end up with a debug and release wombatforensics executable in the respective sub directory.

Notes: Currently, only a debug version compiles since I haven't done any releases yet, so the file should be bigger than the released version. Use the software and report any software bugs/feature requests back to me so I can work on them.