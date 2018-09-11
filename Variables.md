## Using Vars

You can define and using varaible inside commands
They are always inside bracket '{' '}'

###### Example: 
`-c src.cpp -o obj/{wPlatform}/MyProject/`


You can set a variable using this form: 
`-{YourVar}="Value"`


## Built-in Vars List

Variable beginning with 'w' have internal use by Cwc and have default value. You can also redefine these variables.

Usual variables prefix:

Prefix| Description | Example
--- | --- | ---
**s** | String | -{sName} = "Bob"
**p** | Path | -{pExe} = "C:/Project/"
**n** | Number | -{nTotal} = 5
**b** | Boolean | -{bIsBool} = true



***

#### wOpt : (Debug/O2/O3/OS)
Optimisation Level

***
#### wPath_Output: (Path)
Current working directory

***
