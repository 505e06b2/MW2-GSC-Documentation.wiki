# API Reference
Useful links: 
* https://wiki.zeroy.com/index.php?title=Call_of_Duty_4:_Scripting_Reference_-_Math
* https://github.com/shit-ware/IW4/blob/master/common_scripts/utility.gsc
* https://github.com/Flo122/Mw2/blob/master/AwesomeMod/Cleane%20Mod-Files/common_scripts/utility.gsc
<hr>

### random( \<array\> )
Return a random value from an array  
```JS
elements = [];
elements[elements.size] = "a";
elements[elements.size] = "b";
elements[elements.size] = "c";

random_value = random(elements);
```
Include: `common_scripts\utility.gsc`  
<hr>

### cointoss()
Return a random boolean (50/50)
```JS
random_value = cointoss(); //true or false
```
Include: `common_scripts\utility.gsc`  
<hr>

### randomVector( \<num\> )
Return a random vector centered on \<num\>
```JS
direction = randomVector(1);
```
Include: `common_scripts\utility.gsc`  
<hr>

### randomVectorRange( \<num_min\>, \<num_max\> )
Return a random vector centered between \<num_min\> and \<num_max\>
```JS
direction = randomVectorRange(5, 10)
```
Include: `common_scripts\utility.gsc`  
<hr>

### randomInt( \<max\> )
Return a random integer between 0 and \<max\>-1
```JS
random_value = randomInt(3); //possible contents: 0, 1, 2
```
<hr>

### randomIntRange( \<min\>, \<max\> )
Return a random integer between \<min\> and \<max\>-1
```JS
random_value = randomInt(2, 5); //possible contents: 2, 3, 4
```
<hr>

### randomFloat( \<max\> )
Return a random float in the range: 0 <= x < max
```JS
random_value = randomFloat(1); //could equal any number >= 0 and < 1
```
<hr>

### randomFloatRange( \<min\>, \<max\> )
Return a random float in the range: min <= x < max
```JS
random_value = randomFloatRange(1, 2); //could equal any number >= 1 and < 2
```