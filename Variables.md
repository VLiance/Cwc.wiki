## Using Vars

You can define and using varaible inside commands
They are always inside bracket '{' '}'

###### Example: 
`-c src.cpp -o obj/{wPlatform}/MyProject/`


You can set a variable using this form: 
`-{YourVar}="Value"`


## Built-in Vars List

Variable beginning with 'w' have internal use by Cwc and have default value. You can also redefine these variables.

***

#### wOpt : (Debug/O2/O3/OS)
Optimisation Level

***
#### wDir : (Path)
Current working directory

***
