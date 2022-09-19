# Random increment function memory shit idk
The original scope of the project was to emulate a turing machine, and so it inits a list of 60k elements. We can increment the value at the current location:
```
inc
```
We can decrement it:
```
dec
```
We can move the pointer to another value in the list:
```
[ SHIFT RIGHT ] 
right
[ SHIFT LEFT ] 
left
[ GO TO N POSITION ] 
goto n
```
To print the value at the current pointer location, use:
```
out
```
The language, however, can do much more now. Check the sidebar to go to the variable page. 