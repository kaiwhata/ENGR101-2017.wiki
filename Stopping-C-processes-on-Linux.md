#Stopping specific C processes in linux

To kill a specific process in linux first you must determine the process id `pid`. In C you can get your program to print out it's pid by:

`#include <unistd.h>`

`#include <stdio.h>`

`int main(void){`

`   printf("My process ID : %d\n", getpid());`

`   return 0;}`

Then to kill the process simply type:

`kill <process_id>`