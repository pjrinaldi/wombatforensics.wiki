So until I get a release finished, here are instructions to get Wombat Forensics compiled on your own. This has been tested to work on Arch Linux with the BlackArch repo's enabled for easy forensic tool access.

1. Install Qt5.12.3 (I am using package management right now, I have qt installer version 5.12.3 installed if I want to switch to that for compilation).
2. Install the additional packages (and their dependencies) through pacman: libewf, afflib, sleuthkit, libtar, gst-plugins-* for video, and image filters for viewing images, such as libjpeg, libpng, etc.
3. sudo cp tskextra/*.h to their respective directories in /usr/include/tsk/* fs->fs, vs->vs, base->base
4. run "make", if it fails, run: "qmake wombatforensics.pro", then run "make" again.

That's it... you should end up with a debug and release wombatforensics executable in the respective sub directory. run it from there, or sudo cp it to /usr/local/install and you are good to go.

Use the software and report any software bugs/feature requests back to me so I can work on them.