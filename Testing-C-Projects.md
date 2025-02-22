# Some stuff that deems important to known / have been understood:

## C03

* ex 03: 
  * What are the dangers connected with **strcat** and similar with **strncat** ?
  * Why do these problems not appear in **strlcat** ?
  * If time allows: Discuss what I would like to call *Higher is Higher* principle:  
    Higher declared variable (in source code) has higher (stack) memory address;  
    Different problems might occur by the call of `strcat (dest, src)` (resp. `ft_strcat (dest, src)`)
    depending on whether dest or src is declared first, e.g. 
    * In 
      ```
      char arr_dest[10];
      char arr_src[20];
      ``` 
      a segfault is likely to happen
    * In 
      ```
      char arr_src[20];
      char arr_dest[10];
      ```
      it might be that  strcat  overwrites the beginning of the array `arr_src`.