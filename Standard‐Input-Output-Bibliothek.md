## fwrite
Write block of data to stream. Writes an array of count elements, each one with a size of size bytes, from the block of memory pointed by ptr to the current position in the stream.

### Beispiel
```
/* fwrite example : write buffer */
#include <stdio.h>

int main ()
{
  FILE * pFile;
  char buffer[] = { 'x' , 'y' , 'z' };
  pFile = fopen ("myfile.bin", "wb");
  fwrite (buffer , sizeof(char), sizeof(buffer), pFile);
  fclose (pFile);
  return 0;
}
```
