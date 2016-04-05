#Basic C Programs

##Minimum C Program

```C
# include <stdio.h>

int main(){
   printf("Hello Student");
   return 0; // This is a comment
}
```

##Declaring Variables

```C
# include <stdio.h>
int main(){
   int number = 120;
   printf("%d", number );
   return 0;
}
```
##Conditional Statements
```C
# include <stdio.h>
int main(){
   int number = 120;
   printf("%d", number );
   return 0;
}
```
##For Loops
```C
# include <stdio.h>
int main(){
   for(i=0; i<10; i++){
      printf("%d", i);
   return 0;
}
```
##While Loops
```C
# include <stdio.h>
int main(){
   int number = 12
   while(true){
      printf("%d", number);
   return 0;
}
```
##User input
```C
#include <stdio.h>
int main( ) {

   char str[100];
   int i;

   printf( "Enter a value :");
   scanf("%s %d", str, &i);

   printf( "\nYou entered: %s %d ", str, i);

   return 0;
}
```