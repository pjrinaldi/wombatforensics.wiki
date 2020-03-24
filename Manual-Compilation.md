To simplify manual compilation, I have added archinstall.sh to the main repository, which you can run to implement all the needed per-requisites to compile wombatforensics and install its dependencies. This script installs afflib from the AUR.

So until I get a release finished, here are instructions to get Wombat Forensics compiled on your own. This has been tested to work on Arch Linux with either the BlackArch repo's enabled for easy forensic tool access or using afflib from the AUR.

1. Install Qt5.14.1 (I am using package management right now, I have qt installer version 5.14.1 installed if I want to switch to that for compilation).
2. Install the additional packages (and their dependencies) through pacman: libewf, afflib (AUR), sleuthkit, libtar, qtav, ffmpegthumbnailer, imagemagick, gst-plugins-*, gst-libav, gst-transcoder for video, and image filters for viewing images, such as libjpeg, libpng, etc.
3. sudo cp tskextra/*.h to their respective directories in /usr/include/tsk/* fs->fs, vs->vs, base->base
4. run: "qmake wombatforensics.pro", then run "make".

That's it... you should end up with a debug and release wombatforensics binary in the respective sub directory. run it from there, or sudo cp it to /usr/local/bin and you are good to go.

Since we are at v0.2, it is best to run the debug version if you want to report any bugs. I would appreciate anyone using it to report bugs as you come across them.

I run it in gnu debugger (gdb):
1. gdb debug/wombatforensics
2. run
If an error occurs, type
3. backtrace
this will provide where the error occurs, then you can shoot me a bug with the code, function, and line that failed, such as i index out of range, wombatfunctions.cpp:57

Use the software and report any software bugs or feature requests back to me so I can work on them.