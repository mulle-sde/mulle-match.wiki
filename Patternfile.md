A patternfile is a sequence of [patterns](Pattern). 
Patterns are separated by linefeeds.
Empty lines are ignored.
Lines leading with '#' are ignored.

Example:

```
# match some stuff
*.c
*.h

!old/*.c
```
