## TOOLCHAIN USED 
The toolchain I am using is aarch64-linux-gcc


## BUILD COMMAND USED:
Since I am using make, the command I use to build the files is "make all"


## RUNTIME LOADER CHOICE:
I used $ORIGIN to search for dynamic libraries in runtime as it is libraries sit in a known path relative to the binary (such as $ORIGIN/../lib), keeping behavior tied to the binary rather than the caller's shell environment.