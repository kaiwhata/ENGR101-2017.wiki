#Compiling C programs 
C is a language that can work with numbers in binary format and perform other low-level machine code commands, unlike some other high level languages (e.g. Java or Python). You will use C for much of your work in ENGR101 and it features heavily in the core code for many operating systems (most notably Linux). C is a complied language (like java) so we will initially use an IDE, Code::Blocks, to make the compilation and execution of your code simpler. Launch Code::Blocks from your ECS machine (under the 'Development' heading in the Start Menu). 

##Using Code::Blocks
We have provided a C library for you to use to interface with the ADC on the RPi. It is called LibE101.so and an up to date version can be downloaded from this repository [here](http://github.com/kaiwhata/ENGR101-2016/blob/master/libE101.so). To load an external library for use with C you need to locate a .so (Shared Object) file. Right click on your project name in Code::Blocks (the file with the coloured square icon) and choose 'build options'. Then select the 'Linker Settings' tab, click the 'Add' button and choose the LibE101.so file from where you downloaded it to. 

Once you have a C program in a Code::Blocks page, save it with the title my_scriptname.cpp and click the green arrow +yellow gear in the toolbar to compile and then execute your code.  

##Using the command line (like a BOSS)

We recommend you use command line to compile your program. This way you can modify and compile your program remotely (see the SSH Wiki page). Navigate to the folder you want using your basic linux commands, `ls` and `cd`. Once in desired location you can invoke C compiler by typing `gcc -o output input.cpp`. If the input file **input.cpp** (name can be anything with a .cpp extension) is present and there are no errors in the program, an executable file called **output** will be produced. You can then run the program by typing `./output`.

To compile the program with a C library use:
```bash
sudo gcc -L/usr/lib -o output input.cpp -lE101
```
For this to work a copy of LibE101.so must be in `/usr/lib/`. You can use the `git clone` command to clone a copy of it to your RPi is your LibE101.so is missing or outdated.

For the command above the **-L** option specifies the location of the library and the **-l** option specifies the library name. The **-Wall** option can be added to show all warnings during compilation.

###Including math functions
If you want to include math functions like powers and trigonometric functions into your program you must include the `#include math.h` line at the top of you program with the other library imports and must change your `gcc` command (or your `makefile`) to include the `-lm` flag. (`-lm` stands for *link math libraries*) 

##Using a makefile
Amazingly we don't like typing the commands above - there are lot of finnicky things that are easy to get wrong. So we (being the lovely people we are) have made it so that to run your code on the RPis you can also just type `make` into the command line (when in the same directory as the input.cpp file) and it will run the above command for you.
For this to work you will need a **makefile** which you can find [here](http://github.com/kaiwhata/ENGR101-2016/blob/master/makefile). Simply download it to the same directory as your input.cpp file before running your make command.

Once your `make` command has completed, you can then run the program by typing `./output`. You can ask a demonstrator why this works or you will learn it when you take NWEN241 (Hint: it's called a makefile and if you're curious you can browse it's contents on this repository)
