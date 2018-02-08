So in pseudo shellcode, this is what happens if you were to match a hardcoded
filename `x/foo.c` against the patternfile directories:

``` 
match()
{
   if patterndir_match "ignore.d" 
   then
      return $NO
   fi 
   if patterndir_match "match.d" 
   then
      return $YES
   fi 
   return $NO
}
``` 

The results of the patternfiles are ORed together:

```
patterndir_match()
{
   folder=$1

   for patternfile in $folder
   do
      if patternfile_match < ${patternfile}
      then  
         return $YES
      fi
   done
   return $NO
}
```


The results of the *patterns* are ANDed together:

```
patternfile_match()
{
   while read pattern
   do
      case "x/foo.c" in
         ${pattern})
            return $NO
      ;;
   done
   return $YES
}
```