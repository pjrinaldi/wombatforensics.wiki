To simplify manual compilation, I have added an archinstall.sh script.

This script can be run to implement all the needed pre-requisites to compile wombatforensics and install its dependencies. This script installs afflib from the AUR.

So until I get a release finished, here are instructions to get Wombat Forensics compiled on your own. This has been tested to work on Arch Linux. It is probably easier to just reference the script to determine what should be installed, as it isn't much of a script.

1. Download the v0.4 assets from the releases page: [wombat forensics v0.4 tar.gz](https://github.com/pjrinaldi/wombatforensics/archive/refs/tags/v0.4.tar.gz)
2. tar -xzf the downloaded file.
3. run the archinstall.sh script

Since we are at v0.4, it is best to run the debug version if you want to report any bugs. I would appreciate anyone using it to report bugs as you come across them.

I run it in gnu debugger (gdb):
1. gdb debug/wombatforensics
2. run
If an error occurs, type
3. backtrace
this will provide where the error occurs, then you can shoot me a bug with the code, function, and line that failed, such as i index out of range, wombatfunctions.cpp:57

Use the software and report any software bugs or feature requests back to me so I can work on them.