#Timing with C programs

The following code retrieves the system time in seconds and then prints it out.
To calculate how long a process takes you can call the `time(NULL);` command twice and subtract one from the other to get the time difference in seconds.

`#include <stdio.h>`

`#include <time.h>`


`int main ()`

`{`

`    time_t sec;`

`    sec = time (NULL);`

`    printf ("Number of hours since January 1, 1970 is %ld \n", sec/3600);`

`    return 0;`

`}`