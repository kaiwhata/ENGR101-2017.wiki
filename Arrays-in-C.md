#Using arrays with C

```C
#include <stdio.h>
 
int main () {

   int n[ 10 ]; /* n is an array of 10 integers */
   int i,j;
 
   /* initialize elements of array n to 0 */         
   for ( i = 0; i < 10; i++ ) {
      n[ i ] = i + 2; /* set element at location i to i + 2 */
   }
   
   printf("Element[2] = %d\n", n[2] );
   
   return 0;}
```