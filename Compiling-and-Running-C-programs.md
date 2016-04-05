#Compiling C programs 


##Using Code::Blocks

##Using the command line (like a BOSS)

We recommend you use command line to compile your program. This way you can modify and compile your program remotely (see the SSH Wiki page). Navigate to the folder you want using your basic linux commands, `ls` and `cd`. Once in desired location you can invoke C compiler by typing `gcc -o output input.cpp`. If the input file **input.cpp** (name can be anything with a .cpp extension) is present and there are no errors in the program, an executable file called **output** will be produced. You can then run the program by typing `./output`.

To compile the program with a C library use:
```bash
sudo gcc -L/usr/lib -o lt lt.cpp -lE101
```
For this to work a copy of LibE101.so must be in `/usr/lib/`. You can use the `git clone` command to clone a copy of it to your RPi is your LibE101.so is missing or outdated.

For the command above the **-L** option specifies the location of the library and the **-l** option specifies the library name. The **-Wall** option can be added to show all warnings during compilation.

